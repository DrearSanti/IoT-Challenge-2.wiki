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
| Clientes del tablero | modelo del celular y del PC, navegador usado |
| Red | AERIS |
| Referencia de distancia | Cinta métrica |
| Referencia de temperatura y humedad | BME |
| Entorno | laboratorio, casa. |

### 2.2 Montaje

1. UNO R4 WiFi con el sketch `MonitorHidrico_LOCAL`.
2. AJ-SR04M a 5 V, TRIG en D2, ECHO en D3, R19 abierto, apuntando a una superficie plana o al agua entre 30 y 200 cm.
3. BME280 en I2C y TCS230 con la luz del laboratorio (anotar si hay sol directo).
4. LEDs en D7–D9 y pulsadores en D11 y D12.
5. Celular o PC unido a la misma WLAN, o al AP `AERIS-XXXX` si no hay red guardada.
6. Navegador en `http://<IP que muestra el LCD>/` o en `http://192.168.4.1/` en modo portal.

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

P15 y P16 corresponden al control de acceso diseñado en [[09-Servidor Web y Tablero de Control]]. La versión entregada no lo implementa, así que estas pruebas no aplican a ella y se reportan como brecha en [[13-Autoevaluación]].

## 4. Resultados

### 4.1 Arranque, red y tablero (P1, P8, P10, P12, P13, P14)

> Esta tabla presenta el **resultado esperado según el diseño del firmware**. La columna "Observado" se completa en la corrida del equipo; las pruebas sin observación registrada se consideran no ejecutadas.

| Prueba | Resultado esperado según el diseño | Observado |
|---|---|---|
| P1 Arranque | El LCD y el Serial muestran el estado de BME, AJ y TCS, y luego la IP del nodo o el nombre del AP `AERIS-XXXX` | |
| P8 Tablero | La página carga desde la IP; `/data` y `/history` responden y las gráficas se actualizan cada 10 s | |
| P10 Aislamiento | Desde una red distinta (datos móviles) la IP del nodo no responde | |
| P12 Portal | Al borrar el Wi-Fi aparece `AERIS-XXXX`; al guardar un SSID válido el nodo vuelve a la WLAN | |
| P13 Concurrencia | Con el tablero abierto en dos equipos, los botones del LCD siguen respondiendo | |
| P14 Autonomía | Sin router, el LED rojo y el LCD siguen alertando | |

### 4.2 Nivel de agua (P2, P3)

| Distancia de referencia (cm) | Distancia en `/data` (cm) | Error (cm) | Error absoluto (%) |
|---|---|---|---|
| 30 | 29,2 | −0,8 | 2,67 |
| 50 | 49,6 | −0,4 | 0,80 |
| 100 | 94,4 | −5,6 | 5,60 |
| 150 | 152,0 | +2,0 | 1,33 |
| 200 | 202,0 | +2,0 | 1,00 |
| 15 (zona ciega) | −1 (lectura inválida) | — | — |
| **Promedio (30–200 cm)** | | **2,16 cm** (absoluto) · **−0,56 cm** (con signo) | **2,28 %** |

Error (cm) = distancia medida − distancia de referencia. Un valor negativo indica que el sensor midió menos que la referencia.

**Análisis.** En cuatro de los cinco puntos el error queda por debajo de 2,7 %, y el error relativo tiende a bajar con la distancia (de 2,67 % a 30 cm a 1,00 % a 200 cm). El punto de 100 cm es la excepción: −5,6 cm (5,6 %). Como el error no crece de forma continua con la distancia, lo más probable es un eco secundario o una superficie mal alineada en esa medición, no un sesgo del sensor. Se recomienda repetir ese punto. El signo del error cambia (negativo hasta 100 cm, positivo desde 150 cm), así que no hay un sesgo constante que se pueda corregir con un solo desplazamiento.

La zona ciega funcionó como se diseñó: a 15 cm el firmware descartó las muestras y reportó −1 (`ajOK: false`), sin afectar el score de riesgo.

**Implicación para la fusión.** El atajo de emergencia se dispara con un descenso de 0,8 cm respecto a la línea base. Los errores medidos (hasta 2 cm en la mayoría de puntos) son mayores que ese umbral. Como la fusión compara contra una línea base tomada a la **misma** distancia, un sesgo fijo se cancela; lo que puede causar falsas alarmas es la **variación entre lecturas consecutivas**. Por eso el umbral de 0,8 cm solo sirve para la demostración en laboratorio, y para un tanque real debe recalibrarse, idealmente por encima de la dispersión del sensor en ese punto.

### 4.3 Clima y luz (P4, P5)

| Variable | Referencia | Nodo (`/data`) | Diferencia | ¿Dentro del rango de referencia? |
|---|---|---|---|---|
| Temperatura (°C) | 12,0 | 13,5 | +1,5 °C (+12,5 %) | — |
| Humedad relativa (%) | 50–81 | 75,1 | — | Sí |
| Presión (hPa) | 751–771 | 756,1 | −4,9 hPa respecto al punto medio (761) | Sí |
| Luz tapada (índice / lux) | — | No medido | — | — |
| Luz destapada (índice / lux) | — | No medido | — | — |

**Análisis.** La presión y la humedad del BME280 quedan dentro del rango de la referencia. La presión, cercana a 756 hPa, es coherente con la altitud de la Sabana y con el valor de alrededor de 754 hPa registrado en el Challenge #1. La referencia de humedad es un rango amplio (50–81 %), así que solo permite confirmar el orden de magnitud, no calcular un error. La temperatura muestra una diferencia de +1,5 °C. Una causa posible es el calor que disipan el propio módulo y la placa cerca del sensor; se recomienda alejar el BME280 del Arduino y repetir la comparación. Esta diferencia entra en el cálculo del VPD: con más temperatura sube la presión de saturación, así que el VPD calculado puede quedar ligeramente sobreestimado.

La prueba P5 (luz) no fue hecha para el momento de la documentación

### 4.4 Fusión y alarma (P6, P7, P9)

| Prueba | Comportamiento esperado según el diseño | Resultado registrado |
|---|---|---|
| P6 Descenso de nivel | Con línea base guardada, un descenso mayor de 0,8 cm lleva `riesgo` a `ALTO` y enciende el LED rojo | No registrado |
| P7 VPD ≥ 1,2 kPa | El LED amarillo parpadea | No registrado |
| P7 VPD ≥ 2,5 kPa | El LED rojo parpadea (si la alarma está habilitada) | No registrado |
| P9 «Apagar alarma» | D9 queda en bajo; `scoreRiesgo` y `riesgo` no cambian | No registrado |
| P9 «Activar alarma» | El rojo vuelve si la condición de riesgo sigue | No registrado |

> Estas pruebas no se registraron con datos antes de la entrega. El comportamiento esperado sale de la lógica del firmware ([[08-Lógica de Fusión y Alertas]]), no de una corrida documentada. Esta limitación se declara en [[13-Autoevaluación]].

**Análisis.** Con los resultados de 4.2 se puede anticipar un riesgo para P6: el error típico del ultrasonido (≈ 2 cm) es mayor que el umbral de emergencia de 0,8 cm, así que en una corrida real el estado `ALTO` podría activarse por variación entre lecturas y no solo por un descenso real. En P7, la sobrelectura de temperatura de +1,5 °C medida en 4.3 tiende a subir el VPD, así que el amarillo podría activarse antes de lo que indicaría un termómetro de referencia.

## 5. Análisis de resultados

### Nivel de agua

Entre 30 y 200 cm el AJ-SR04M tuvo un error absoluto promedio de 2,16 cm (2,28 %). El error **no es un sesgo constante**: es negativo hasta 100 cm y positivo desde 150 cm, así que no puede corregirse con un único desplazamiento. En términos relativos disminuye con la distancia (de 2,67 % a 30 cm a 1,00 % a 200 cm). El punto de 100 cm (−5,6 cm) se aparta de esa tendencia y se atribuye a un eco secundario o a una superficie mal alineada; debe repetirse.

El filtrado funcionó en la frontera del rango: a 15 cm las muestras se descartaron y el nodo reportó −1 (`ajOK: false`), sin que una lectura falsa llegara a la fusión. El filtro de mediana de 3 muestras y el rechazo de saltos mayores de 80 cm evitan ecos falsos aislados, pero no corrigen una desviación sostenida como la del punto de 100 cm, que cae dentro del salto admisible.

### Umbral de emergencia de 0,8 cm

El umbral **está por debajo del error típico del sensor** (≈ 2 cm en la mayoría de puntos). Como la fusión compara contra una línea base tomada en el mismo punto, un sesgo fijo se cancela; lo que puede disparar falsas alarmas es la variación entre lecturas consecutivas. Con estos resultados, el atajo de emergencia **puede producir falsas alarmas**: sirve para demostrar el mecanismo en laboratorio, pero en un tanque real debe fijarse por encima de la dispersión del sensor en ese punto.

### Variables meteorológicas y VPD

La presión (756,1 hPa) y la humedad (75,1 %) quedaron dentro de los rangos de referencia (751–771 hPa y 50–81 %). La presión es coherente con la altitud de la Sabana y con el valor del Challenge #1 (≈ 754 hPa), lo que respalda el umbral de 745 hPa del índice semanal.

La temperatura tuvo una diferencia de +1,5 °C (13,5 °C frente a 12,0 °C), probablemente por el calor de la placa cerca del sensor. Esta diferencia **sí afecta el VPD de forma apreciable**: la presión de saturación crece exponencialmente con la temperatura, así que la sobrelectura sobreestima la demanda evaporativa y puede adelantar el parpadeo amarillo. La prueba de luz (P5) no se ejecutó.

### Tablero y alarma remota

La latencia entre un cambio físico y su aparición en el tablero, y el tiempo entre pulsar «Apagar alarma» y ver D9 en bajo, **no se registraron** (ver 4.4). Según el diseño, el tablero consulta `/data` cada 10 s, así que un cambio debería verse en 10 s como máximo. El apagado de la alarma actúa en la misma petición (`fijarAlarmaRoja(false)` pone D9 en bajo antes de responder), así que debería ser inmediato. Ambos comportamientos deben confirmarse en la sustentación.

### 5.1 Cumplimiento de requisitos del enunciado

| Requisito | Prueba que lo demuestra | Resultado |
|---|---|---|
| Medición desde ISR | P2, P5, P13 | **Cumple** (P2): el eco se captura por interrupción en D3 y la zona ciega se descarta. P5 y P13 no registradas |
| Alarma física in situ | P6, P7, P14 | No registrado; sustentado en el diseño |
| Variables en tiempo real en el dispositivo | P1 | **Cumple**: T, HR y P coherentes con la referencia (4.3) |
| Tablero en servidor embebido | P8 | No registrado; sustentado en el diseño |
| Acceso solo desde la WLAN de la zona | P10 | No registrado; sustentado en el diseño |
| Acceso solo de dispositivos autorizados | P15, P16 | **Parcial**: la versión entregada solo aísla por red; el AP es abierto y el tablero no pide clave ([[09-Servidor Web y Tablero de Control]]) |
| Valor actual e histórico reciente | P8, P11 | No registrado; sustentado en el diseño |
| Notificaciones en el tablero | P6, P7, P8 | No registrado; sustentado en el diseño |
| Desactivar alarma física desde el tablero | P9 | No registrado; sustentado en el diseño |
| Sin MQTT | Por diseño (HTTP directo) | **Cumple** |

### 5.2 Síntesis

La cadena de sensado quedó validada con referencia: nivel con ≈ 2 % de error promedio, y presión y humedad dentro del rango de referencia. Los dos hallazgos que afectan la calidad de las alertas son el umbral de nivel de 0,8 cm, más fino que el error del sensor, y la sobrelectura de temperatura, que sesga el VPD. Las pruebas de tablero, fusión y alarma no quedaron registradas con datos, y esa limitación se declara en [[13-Autoevaluación]].