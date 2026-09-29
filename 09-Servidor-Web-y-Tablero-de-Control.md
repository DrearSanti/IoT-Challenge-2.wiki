Esta página documenta el servidor HTTP embebido en el Arduino UNO R4 WiFi, el tablero de control que entrega y cómo se restringe el acceso a la WLAN de la zona.

---

## 1. Requisitos del enunciado y respuesta

| Requisito | Implementación |
|---|---|
| Tablero alojado en un servidor web **embebido** | `WiFiServer` en el puerto 80 del UNO R4 WiFi. La página vive en la flash (`dashboard_page.h`) |
| Conectado a la WLAN de la Alcaldía | Modo estación con la credencial guardada en EEPROM |
| Acceso desde navegador en PC o celular | HTML, CSS y JavaScript sin dependencias externas |
| Acceso restringido a la WLAN de la zona | El nodo solo tiene IP privada dentro de esa WLAN; no hay reenvío de puertos ni servicio en la nube |
| Acceso restringido a **dispositivos autorizados** | **Parcial**: solo la clave de la WLAN (ver sección 6) |
| Valor actual e histórico reciente | `GET /data` y `GET /history` |
| Notificaciones | Lista de alertas en el tablero y anillo de riesgo |
| Desactivar alarmas físicas | Botón **Apagar alarma** → `GET /alarmoff` |
| No MQTT | HTTP/1.1 directo entre navegador y nodo [14] |

## 2. Modos de red

| Modo | Cuándo | Acceso al tablero |
|---|---|---|
| Estación (STA) | Hay SSID válido en EEPROM y el nodo se une a la WLAN | `http://<IP que muestra el LCD>/` desde cualquier equipo de esa WLAN |
| Punto de acceso (AP) | No hay credencial, o fallan 8 reintentos de 15 s (≈ 2 min sin red), o se pide desde el menú / BTN1+BTN2 / `/wifi/portal` | Red `AERIS-XXXX` (XXXX sale de la MAC). Tablero en `http://192.168.4.1/`. Un DNS cautivo [17] responde cualquier nombre con la IP del nodo |

La hora se pide por NTP [15] (`WiFi.getTime()` o un paquete UDP al puerto 123) solo si hay salida a internet; se resincroniza cada 6 h. `comprobarInternet` abre una conexión al puerto 80 de `example.com` cada 30 s solo para decidir si el LCD muestra «Conectado» o «Sin acceso»: **no envía mediciones fuera de la WLAN**.

## 3. Servidor HTTP cooperativo

- **Dos ranuras de cliente** atendidas por turnos (`aceptarHttp`). Es el máximo de navegadores simultáneos.
- **Respuestas cortas** (`/data`, `/alarmoff`, `/alarmon`, `/heart`, `/matrixoff`, `/setinterval`) se responden en una sola vuelta.
- **Respuestas largas** (`/history`, la página, `/measure`) cambian de fase y continúan en vueltas siguientes. La página se envía en trozos de 480 bytes para no bloquear la medición ni los botones.
- Si una cabecera tarda más de 1500 ms, se libera la ranura.
- Cabeceras: `Cache-Control: no-store` y `Connection: close`. CORS permite `GET` y `OPTIONS` para el visor del PC.

## 4. Rutas HTTP

| Ruta | Disponible | Efecto |
|---|---|---|
| `GET /` y cualquier ruta no listada | Siempre | Página del tablero |
| `GET /data` | Siempre | JSON en vivo. No mide de nuevo |
| `GET /history` | Siempre | Anillo de hasta 160 registros |
| `GET /measure` | Siempre | Mide, recalcula el riesgo y guarda una fila manual |
| `GET /savebase` | Siempre | Igual que medir y además fija la línea base |
| `GET /setinterval?m=` | Siempre | Intervalo automático; `m` ∈ {0, 15, 60, 360} |
| `GET /alarmoff` | Siempre | LED rojo en bajo. Responde `ALARMA APAGADA` |
| `GET /alarmon` | Siempre | Vuelve a permitir el LED rojo. Responde `ALARMA ACTIVADA` |
| `GET /heart` / `GET /matrixoff` | Siempre | Matriz en corazón / apagada |
| `GET /wifi` | Siempre | Formulario de SSID y clave |
| `GET /wifi/portal` | Solo en estación | Abre el AP |
| `GET /scan` | Solo en portal | Lista las redes visibles |
| `GET /save?s=&p=` | Solo en portal | Guarda la clave e intenta unirse |
| `OPTIONS` | Siempre | 204 con CORS |

### Campos de `GET /data`

Lo arma `imprimirJsonTelemetria`.

| Campo | Significado |
|---|---|
| `wifi`, `modoWifi` | `"Conectado"`, `"Desconectado"` o `"Portal AP"`; `"STA"` o `"AP"` |
| `ssid`, `ip`, `rssi` | Red, IP del nodo y señal en dBm (0 si no está conectado) |
| `internet` | `"Conectado"` o `"Sin acceso"` (prueba a `example.com:80`, no envía datos) |
| `bmeOK`, `ajOK`, `tcsOK` | Estado de cada sensor |
| `temperatura`, `humedad`, `presion` | °C, % HR y hPa, 2 decimales |
| `distancia` | cm, 2 decimales; −1 si no hay eco válido |
| `luz`, `lux` | Índice del TCS230 (`1 000 000 / ancho`, −1 sin pulso) y lux aproximados (`luz × 1,5`) |
| `vpd`, `evaporacion` | kPa (3 decimales) y probabilidad en % |
| `scoreRiesgo`, `riesgo` | Score 0–100 y `"BAJO"`, `"MEDIO"`, `"ALTO"` o `"SIN BASE"` |
| `alarmaRoja` | `true` si el LED rojo puede encenderse; `false` si el tablero lo apagó |
| `baseGuardada` | Si ya hay línea base |
| `alertaLargoPlazo`, `semanasAltoRiesgo` | Alerta de sequía por semanas consecutivas y cuántas van |
| `autoCantidad`, `scoreAuto`, `estadoAuto` | Simulación automática del menú |
| `matriz` | `"Corazon"`, `"Sistema OK"` o `"Apagada"` |
| `historyCount`, `historyAutoMin` | Registros en el anillo (máx. 160) e intervalo automático |
| `timeOK`, `epoch`, `uptime` | Si hay hora NTP, segundos UTC y segundos desde el encendido |

## 5. Tablero de control

El navegador pide `/history` al cargar y `/data` cada 10 s, acumula 120 puntos en vivo y organiza la información en cuatro vistas:

| Vista | Contenido |
|---|---|
| Panel | Valor actual de cada variable, anillo de riesgo y estado de la alarma |
| Tiempo real | Gráficas de los últimos puntos recibidos |
| Histórico | Registros del anillo de la EEPROM, con los manuales marcados |
| Dispositivo | Red, IP, RSSI, estado de sensores, intervalo, matriz y botones de alarma |

Los botones **Apagar alarma** / **Activar alarma** están en Alertas y en Dispositivo. Los umbrales de color de la lista de alertas del navegador (temperatura 8–38 °C, humedad 20–95 %, presión 650–850 hPa, VPD 0,1–2,2 kPa, evaporación 75 %, riesgo 75 %) solo sirven para pintar la lista; **no** mueven los LEDs, que dependen de la lógica del firmware.

## 6. Restricción de acceso

### 6.1 Lo que está implementado: la red

- El servidor solo existe dentro de la WLAN a la que se une el nodo, o dentro de su propio AP. No tiene IP pública, no usa reenvío de puertos y no publica datos en la nube.
- Entrar a la WLAN de la zona exige su clave WPA2 (IEEE 802.11 [13]).

### 6.2 Brecha frente al enunciado: dispositivos autorizados

En la versión entregada no hay una segunda barrera:

- El punto de acceso de respaldo `AERIS-XXXX` se crea con `WiFi.beginAP(apNombre)`, **sin contraseña**. Además, el nodo lo abre de forma automática si la WLAN se cae unos 2 minutos (8 fallos × 15 s).
- El tablero **no pide usuario ni clave**: cualquier equipo dentro de la WLAN, o conectado al AP, puede abrirlo y usar sus mandos, incluido «Apagar alarma».

Por eso el requisito de acceso "exclusivamente a dispositivos autorizados" queda **parcial**: se cumple el aislamiento respecto a redes externas, pero no la autorización por dispositivo.

### 6.3 Solución diseñada (no implementada en la versión entregada)

1. **AP protegido:** `WiFi.beginAP(apNombre, clave)` con WPA2 (mínimo 8 caracteres).
2. **Usuario y clave en el tablero (HTTP Basic, RFC 7617 [28]):** el servidor ya guarda la cabecera completa de cada petición (hasta 1200 caracteres), así que `despacharHttp` puede buscar la cabecera `Authorization`; si no coincide, responde `401 Unauthorized` con `WWW-Authenticate: Basic realm="AERIS"` y no entrega ni el tablero ni los mandos. El navegador pide la clave una vez y la reenvía en cada consulta del tablero, sin cambiar `dashboard.html`.

**Limitaciones de esa solución:** sin HTTPS la credencial viaja codificada en Base64, no cifrada, dentro de la WLAN; y el servidor responde CORS con `Access-Control-Allow-Origin: *`. Ambos quedan como trabajo futuro.

## 7. Visor del PC (auxiliar)

Durante el desarrollo se usó un visor en React con Vite (`npm run dev`, puerto 5174) que lee las mismas rutas del UNO, directamente o por el proxy `/arduino`. **No es el servidor** ni forma parte del entregable: el tablero que pide el enunciado es el que sirve el Arduino, y funciona aunque el visor esté apagado.