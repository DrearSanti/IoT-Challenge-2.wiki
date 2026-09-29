Esta página documenta la organización del firmware `MonitorHidrico_LOCAL`, los criterios de diseño de cada módulo y cómo se cumple el requisito de medir desde interrupciones. Los diagramas UML completos están en [[07-Diagramas UML]], la lógica de riesgo en [[08-Lógica de Fusión y Alertas]] y el servidor web en [[09-Servidor Web y Tablero de Control]].

---

## 1. Entorno y dependencias

| Elemento | Descripción |
|---|---|
| Lenguaje | C++ sobre el framework de Arduino |
| Entorno | Arduino IDE 2.x con el core "Arduino UNO R4 Boards" (Renesas) [23] |
| Plataforma | Renesas RA4M1 (Arm Cortex-M4, 48 MHz) del Arduino UNO R4 WiFi [9], [10] |
| Tablero | HTML, CSS y JavaScript en `dashboard.html`, copiado como cadena en `dashboard_page.h` |
| Visor de PC (opcional) | Vite en la carpeta `local/`, puerto 5174 |

### Librerías

| Librería | Origen | Uso |
|---|---|---|
| `WiFiS3` | Core UNO R4 [23] | Estación, punto de acceso, `WiFiServer`, `WiFiClient`, `WiFiUDP`, `WiFi.getTime()` |
| `FspTimer` | Core UNO R4 | Temporizador periódico de 1 kHz para el reloj de tareas |
| `Arduino_LED_Matrix` | Core UNO R4 | Matriz LED 12x8 integrada |
| `EEPROM` | Core UNO R4 | Credenciales Wi-Fi, semanas e histórico |
| `Wire` | Core | Bus I2C del BME280 y del LCD [16] |
| `Adafruit BME280 Library` + `Adafruit Unified Sensor` | Adafruit [21] | Temperatura, humedad y presión |
| `LiquidCrystal_I2C` | F. de Brabander [22] | LCD 16x2 con expansor PCF8574 |
| `math.h`, `string.h`, `stdlib.h` | Biblioteca estándar de C | `exp()` del VPD y manejo de cadenas |
| `dashboard_page.h` | Propio | Página del tablero guardada en la flash |

El sketch no incluye `WiFiSSLClient.h`: no hay conexión cifrada ni envío a la nube.

> ⚠️ PENDIENTE: agregar la versión de cada librería y del core UNO R4 (Arduino IDE → Gestor de librerías / Gestor de placas).

## 2. Organización modular

El sketch es procedural. Los módulos agrupan el estado y las funciones reales del `.ino`.

| Módulo | Responsabilidad | Funciones principales |
|---|---|---|
| Reloj e interrupciones | Avisos de 2 ms y 5 ms; captura de flancos | `iniciarRelojTareas`, `isrReloj`, `isrEcho`, `isrLuz`, `isrBtn1`, `isrBtn2`, `relojMs` |
| Distancia | Ráfaga de 3 muestras, mediana y suavizado | `dispararTrig`, `avanzarDistancia`, `cerrarMuestraDistancia`, `publicarDistanciaLista` |
| Ambiente | BME280 y pulso de luz del TCS230 | `pedirLuz`, `avanzarLuz`, `aproximarLux` |
| Fusión y alarma | VPD, evaporación, score, LEDs, cerrojo de la alarma | `calcularVPD`, `calcularProbabilidadEvaporacion`, `evaluarRiesgo`, `actualizarLeds`, `escribirLedRojo`, `fijarAlarmaRoja`, `calcularScoreSemana` |
| Interfaz física | Menú del LCD, rotación, simulación, matriz | `leerPulsadores`, `accionPulsador1Corto`, `accionPulsador1Largo`, `mostrarRotacion`, `gestionarSimManual` |
| Memoria | Semanas y anillo del histórico web | `guardarRegistroWeb`, `cerrarSemana`, `inicializarHistoricoWeb` |
| Enlace | Estación, punto de acceso, DNS cautivo, NTP | `cargarCredencialesWifi`, `conectarSTA`, `iniciarPortalAP`, `iniciarWiFi`, `gestionarWiFi`, `arrancarNtp`, `comprobarInternet` |
| Servidor HTTP | Atención de hasta dos clientes por turnos | `aceptarHttp`, `atenderServidorWeb`, `despacharHttp`, `pasoHistorico`, `pasoPagina`, `pasoMide`, `imprimirJsonTelemetria` |

## 3. Medición desde interrupciones (requisito del enunciado)

El enunciado exige que la medición se ejecute desde una ISR o un hilo distinto al principal. El UNO R4 no tiene sistema operativo ni hilos, así que se usan **interrupciones**:

| ISR | Disparo | Qué hace | Qué **no** hace |
|---|---|---|---|
| `isrReloj` | `FspTimer` a 1 kHz | `tickMs++`; `pedirRed` cada 2 ms y `pedirSensor` cada 5 ms | No llama a Wi-Fi ni a I2C |
| `isrEcho` | Cambio en D3 | En el flanco de subida guarda `micros()`; en el de bajada calcula el ancho y marca `ecoCapturado` | No convierte a centímetros |
| `isrLuz` | Cambio en D6, solo mientras mide | Guarda el ancho del pulso en bajo del TCS230 | No queda conectada: se desconecta al terminar |
| `isrBtn1`, `isrBtn2` | Cambio en D11 y D12 | Encolan el nivel y el tick | No ejecutan acciones del menú |

Luego, en la tarea de sensores, los datos compartidos se copian **con las interrupciones cerradas** un instante, para que la ISR no los cambie a mitad de la lectura.

## 4. Criterios de diseño

### 4.1 La ISR anota, la tarea calcula

**Problema:** si la medición del eco se hace con `pulseIn()` en el ciclo principal, el servidor HTTP la retrasa o la bloquea.
**Solución:** la ISR guarda el instante exacto del flanco y la tarea hace la conversión `cm = duración × 0,0343 / 2` después.

### 4.2 Tareas cooperativas por turnos

**Problema:** la radio Wi-Fi, el I2C y la EEPROM no se pueden usar desde una interrupción.
**Solución:** `loop()` consume los avisos del temporizador y llama a la tarea de red cada 2 ms y a la de sensores cada 5 ms. Cada tarea avanza un paso de su máquina de estados y regresa. Si el temporizador no arranca, las tareas se llaman en cada vuelta del `loop()`.

### 4.3 Filtro de la distancia

Tres muestras separadas 70 ms, descarte fuera de 20–400 cm, mediana, rechazo de un salto mayor de 80 cm (se acepta a la segunda vez) y suavizado exponencial con α = 0,30. Si las tres muestras fallan, `distancia = −1` y `ajOK = false`.

### 4.4 Luz del TCS230

`avanzarLuz` convierte el ancho del pulso en un índice `1 000 000 / ancho` si el ancho es de al menos 12 µs. Lux aproximado = índice × 1,5. Es una escala relativa, no irradiancia en W/m².

### 4.5 Alarma con cerrojo

`escribirLedRojo` solo enciende D9 si `alarmaRojaActiva` es verdadero. `fijarAlarmaRoja(false)` (desde `/alarmoff`) lo apaga de inmediato. El verde y el amarillo no pasan por el cerrojo. Al reiniciar, el cerrojo vuelve a quedar habilitado.

### 4.6 Credenciales fuera del código

El SSID y la clave de la WLAN se guardan al final de la EEPROM con número mágico, versión y CRC. Si no hay credencial válida o la conexión falla, el nodo abre su propio punto de acceso `AERIS-XXXX`.

> ⚠️ PENDIENTE: si se aplica el arreglo `WiFi.beginAP(apNombre, "clave")`, escribir aquí que el AP queda protegido con WPA2. Si no se aplica, declarar que el AP es una red abierta.

## 5. Temporización

| Evento | Período |
|---|---|
| Aviso de red | 2 ms |
| Aviso de sensores | 5 ms |
| Distancia | 350 ms (ráfaga de 3 muestras a 70 ms) |
| Clima y luz | 2 s |
| Rotación del LCD | 3 s |
| Consulta del tablero (`fetch`) | 10 s |
| Registro automático del histórico | 0, 15, 60 o 360 min (por defecto 360) |
| Cierre de una semana de sequía | 7 días |
| Pérdida de Wi-Fi antes de abrir el AP | 8 fallos × 15 s |

## 6. Estructura de la EEPROM

| Dirección | Bloque | Tamaño | Contenido |
|---|---|---|---|
| 0 | 4 × `Semana` | 4 × 28 B = 112 B | Promedios de nivel, temperatura, humedad, luz y presión mínima/máxima por semana |
| 112 | Índice | 1 B | Semana actual |
| 113 | Hueco | 16 B | Reserva |
| 129 | `MetaHistoricoWeb` | 12 B | Número mágico `0x48575234`, versión, siguiente posición, cantidad e intervalo automático |
| 141 | 160 × `RegistroWeb` | 160 × 40 B = 6400 B | Hora, temperatura, humedad, presión, distancia, luz, VPD, evaporación, score, `flags` y 3 B de reserva |
| 8088 | `WifiCreds` | 104 B | Mágico `0xAE51C0F1`, versión, SSID (33), clave (65) y CRC. Va al **final** de la EEPROM (`EEPROM.length() − sizeof(WifiCreds)`) |

**Uso total: unos 6645 B de los 8192 B de la EEPROM (≈ 81 %).** Los tamaños salen de las estructuras del código con la alineación de 4 bytes del Cortex-M4.

`flags` del registro: bit 0 BME válido, bit 1 ultrasonido válido, bit 2 luz válida, bit 3 medición manual, bit 4 hora relativa al encendido.

## 7. Secuencia de arranque

1. Iniciar el temporizador de tareas.
2. Primera ráfaga de distancia (tope 800 ms) y un pulso de luz (tope 80 ms).
3. Prueba de LEDs.
4. Si BTN1 y BTN2 están presionados, borrar la credencial Wi-Fi.
5. `iniciarWiFi`: estación si hay SSID guardado; si no, portal `AERIS-XXXX`.
6. Si hay internet, pedir la hora por NTP.

## 8. Consumo de recursos

> ⚠️ PENDIENTE: pegar lo que reporta el Arduino IDE al compilar ("El sketch usa X bytes (Y%) del espacio de almacenamiento… Las variables globales usan Z bytes…"). En el Challenge #1 esta sección fue importante porque la SRAM se agotó.

## 9. Documentación del código

El código está en el repositorio: https://github.com/DrearSanti/IoT-Challenge-2/tree/main/firmware/MonitorHidrico_LOCAL

- `MonitorHidrico_LOCAL.ino` (2225 líneas, 105 funciones) empieza con un encabezado que resume la medición por interrupciones, la concurrencia en el RA4M1 y la gestión del Wi-Fi.
- La documentación técnica ampliada de la versión local (rutas, JSON, máquina de Wi-Fi, EEPROM, fórmulas) está en `docs/DOCUMENTACION_VERSION_LOCAL.md` del repositorio.

> ⚠️ PENDIENTE: agregar un comentario corto sobre cada función del `.ino` antes de subirlo. Hoy solo tiene el encabezado.