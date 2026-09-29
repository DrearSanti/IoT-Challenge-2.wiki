Esta página documenta el montaje experimental, el protocolo de pruebas, los resultados obtenidos y su análisis. Las cifras de umbral son las del firmware. Los resultados son los de la corrida del equipo; si una prueba no se ejecutó, se deja en blanco y no se rellena con valores supuestos.

---

## 1. Estrategia de validación

Igual que en el Challenge #1, se usó **integración incremental**: cada componente se valida solo antes de agregar el siguiente. Si algo falla justo después de agregar un elemento, la causa queda acotada a ese elemento.

Orden de integración:

1. Firmware en el UNO R4 WiFi y temporizador de tareas (`FspTimer`).
2. LCD y BME280 en el bus I2C.
3. Ultrasonido AJ-SR04M con la ISR de eco.
4. TCS230 con la ISR de luz.
5. Pulsadores, menú y LEDs.
6. Conexión Wi-Fi (estación y punto de acceso).
7. Servidor HTTP y tablero.
8. Lógica de fusión, alarma y apagado desde el tablero.

## 2. Configuración experimental

### 2.1 Instrumentación y entorno

| Elemento | Descripción |
|---|---|
| Nodo | Arduino UNO R4 WiFi con el firmware `MonitorHidrico_LOCAL` |
| Traza | Monitor serial a 9600 baudios |
| Clientes del tablero | ⚠️ PENDIENTE: modelo del celular y del PC, navegador usado |
| Red | ⚠️ PENDIENTE: WLAN usada (router del laboratorio, hotspot) o AP `AERIS-XXXX` |
| Referencia de distancia | ⚠️ PENDIENTE: cinta métrica / regla |
| Referencia de temperatura y humedad | ⚠️ PENDIENTE: termohigrómetro usado, o "no disponible" |
| Entorno | ⚠️ PENDIENTE: laboratorio, casa, iluminación |

### 2.2 Montaje

1. UNO R4 WiFi con el sketch `MonitorHidrico_LOCAL`.
2. AJ-SR04M a 5 V, TRIG en D2, ECHO en D3, R19 abierto, apuntando a una superficie plana o al agua entre 30 y 200 cm.
3. BME280 en I2C y TCS230 con la luz del laboratorio (anotar si hay sol directo).
4. LEDs en D7–D9 y pulsadores en D11 y D12.
5. Celular o PC unido a la misma WLAN, o al AP `AERIS-XXXX` si no hay red guardada.
6. Navegador en `http://<IP que muestra el LCD>/` o en `http://192.168.4.1/` en modo portal.

> ⚠️ PENDIENTE: si se usó un recipiente con agua (como el montaje con jeringa del Challenge #1), describirlo y agregar una foto.

## 3. Protocolo de pruebas

| Prueba | Acción | Criterio de aceptación |
|---|---|---|
| P1 Arranque | Energizar y leer el LCD y el Serial | Aparece el estado de BME, AJ y TCS, y luego una IP o el nombre del AP |
| P2 Eco | Objeto plano a una distancia conocida entre 20 y 400 cm | `/data` trae `ajOK: true` y una `distancia` del mismo orden que la referencia |
| P3 Zona ciega | Objeto a menos de 20 cm | La muestra no entra como válida. Si las tres fallan, `distancia` = −1 |
| P4 Clima | Comparar T y HR con un instrumento de mano | `bmeOK: true`. Se anota la diferencia |
| P5 Luz | Tapar y destapar el TCS230 | El índice y `lux` cambian. Un pulso menor de 12 µs se rechaza |
| P6 Fusión | Guardar la línea base y luego bajar el nivel (alejar el blanco) más de 0,8 cm | `riesgo` pasa a `ALTO` y el LED rojo enciende si la alarma está habilitada |
| P7 VPD | Acercar calor seco hasta superar 1,2 kPa y 2,5 kPa | Parpadea el amarillo y luego el rojo |
| P8 Tablero | Abrir la IP desde un equipo de la WLAN | La página carga, `/data` y `/history` responden y las gráficas se actualizan cada 10 s |
| P9 Alarma | Con el rojo encendido, pulsar **Apagar alarma** y luego **Activar alarma** | D9 queda en bajo y el score no se borra. Al activar, el rojo vuelve si la condición sigue |
| P10 Aislamiento | Intentar abrir la IP desde otra red (ej. datos móviles) | No hay respuesta: el tablero no está publicado fuera de la WLAN |
| P11 Histórico | `GET /measure` y luego `/history` | La fila nueva trae `manual: true`. El anillo no pasa de 160 |
| P12 Portal | Borrar el Wi-Fi (menú 7 o BTN1 + BTN2 por 4 s) | Aparece `AERIS-XXXX`. Guardar un SSID devuelve el nodo a la WLAN o reabre el AP si la clave falla |
| P13 Concurrencia | Tablero abierto en dos equipos mientras se usa el menú del LCD | Los botones siguen respondiendo y los dos navegadores reciben datos |
| P14 Autonomía de la alerta | Apagar el router con el nodo en riesgo alto | El LED rojo y el LCD siguen alertando sin red |
| P15 Autorización | Desde un equipo de la WLAN, abrir la IP sin usuario/clave y luego con clave incorrecta | El navegador recibe `401` y no ve el tablero ni puede apagar la alarma. Con la clave correcta entra |
| P16 Punto de acceso protegido | Con el nodo en modo portal, intentar unirse a `AERIS-XXXX` desde un celular | La red pide contraseña WPA2; sin ella no hay acceso |

> ⚠️ PENDIENTE: P15 y P16 dependen de que Esteban aplique el arreglo (en el código recibido el AP es una red **abierta** y el tablero no pide clave). Si no se aplica, borrar P15 y P16 de esta tabla y de la 5.1, y dejar la brecha declarada en [[13-Autoevaluación]].

## 4. Resultados

### 4.1 Arranque, red y tablero (P1, P8, P10, P12, P13, P14)

| Prueba | Resultado (cumple / no cumple) | Observación | Evidencia |
|---|---|---|---|
| P1 | | | foto del LCD |
| P8 | | Tiempo de carga de la página: ___ s | captura del tablero |
| P10 | | | captura del error en otra red |
| P12 | | | foto del LCD con `AERIS-XXXX` |
| P13 | | | |
| P14 | | | |
| P15 | | | captura del aviso de usuario y clave |
| P16 | | | captura de la red pidiendo contraseña |

### 4.2 Nivel de agua (P2, P3)

| Distancia de referencia (cm) | Distancia en `/data` (cm) | Error (cm) | Error (%) |
|---|---|---|---|
| 30 | No medido | — | — |
| 50 | No medido | — | — |
| 100 | No medido | — | — |
| 150 | No medido | — | — |
| 200 | No medido | — | — |
| 15 (zona ciega) | No medido | — | — |

> Esta prueba no se ejecutó con instrumento de referencia antes de la entrega. El firmware descarta por diseño las lecturas fuera de 20–400 cm (zona ciega del AJ-SR04M) y filtra cada medida con mediana de 3 muestras y suavizado α = 0,30. La caracterización del error queda como trabajo pendiente y se declara en [[13-Autoevaluación]].
### 4.3 Clima y luz (P4, P5)

| Variable | Referencia | Nodo (`/data`) | Diferencia |
|---|---|---|---|
| Temperatura (°C) | | | |
| Humedad relativa (%) | | | |
| Presión (hPa) | | | |
| Luz tapada (índice / lux) | — | | — |
| Luz destapada (índice / lux) | — | | — |

### 4.4 Fusión y alarma (P6, P7, P9)

| Prueba | Distancia base (cm) | Distancia nueva (cm) | `scoreRiesgo` | `riesgo` | VPD (kPa) | LED encendido | Alarma habilitada |
|---|---|---|---|---|---|---|---|
| P6 | | | | | | | |
| P7 (1,2 kPa) | | | | | | | |
| P7 (2,5 kPa) | | | | | | | |
| P9 (tras apagar) | | | | | | | No |
| P9 (tras activar) | | | | | | | Sí |

### 4.5 Histórico (P11)

> ⚠️ PENDIENTE: pegar un fragmento del JSON de `/history` con la fila `manual: true` y una captura de la gráfica histórica del tablero.

## 5. Análisis de resultados

> ⚠️ PENDIENTE: redactar cuando estén los datos. Guía de lo que debe responder:
> - **Nivel:** ¿el error es constante (sesgo) o aleatorio? ¿Cambia con la distancia? ¿El filtro de mediana y el rechazo de saltos de 80 cm eliminaron los ecos falsos?
> - **Umbral de 0,8 cm:** con el error medido en 4.2, ¿0,8 cm está por encima del ruido del sensor? Si el ruido es parecido a 0,8 cm, el atajo de emergencia puede dar falsas alarmas y hay que decirlo.
> - **Clima:** ¿la diferencia con el termohigrómetro afecta el VPD de forma apreciable?
> - **Tablero:** latencia observada entre un cambio físico y su aparición en el tablero (máximo 10 s por el período de consulta).
> - **Alarma remota:** ¿el tiempo entre pulsar el botón y ver D9 en bajo fue inmediato?
> - **Cumplimiento del enunciado:** tabla de requisito → prueba que lo demuestra → resultado.

### 5.1 Cumplimiento de requisitos del enunciado

| Requisito | Prueba que lo demuestra | Resultado |
|---|---|---|
| Medición desde ISR | P2, P5, P13 | |
| Alarma física in situ | P6, P7, P14 | |
| Variables en tiempo real en el dispositivo | P1 | |
| Tablero en servidor embebido | P8 | |
| Acceso solo desde la WLAN de la zona | P10 | |
| Acceso solo de dispositivos autorizados | P15, P16 | |
| Valor actual e histórico reciente | P8, P11 | |
| Notificaciones en el tablero | P6, P7, P8 | |
| Desactivar alarma física desde el tablero | P9 | |
| Sin MQTT | Por diseño (HTTP directo) | Cumple |