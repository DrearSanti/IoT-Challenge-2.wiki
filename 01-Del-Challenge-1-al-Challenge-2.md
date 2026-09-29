Esta página resume lo más importante del [Challenge #1](https://github.com/DrearSanti/IoT-Challenge-1/wiki) y explica cómo se relaciona con este Challenge #2: qué se reutilizó, qué cambió y qué problemas del primer prototipo se resolvieron en el segundo.

---

## 1. Qué fue el Challenge #1

El Challenge #1 atendió el mismo problema: el riesgo de desabastecimiento hídrico en la Sabana Centro durante el Fenómeno de El Niño de 2026 [1], [2]. El resultado fue un prototipo en carcasa, basado en un **Arduino UNO R3 (ATmega328P)**, que:

- medía nivel de agua con un ultrasonido **AJ-SR04M**, temperatura, humedad y presión con un **BME280**, y un índice de luz con un **TCS230** como proxy de radiación solar;
- combinaba esas señales en **tres evaluaciones complementarias**: un índice de riesgo por variación respecto a una línea base, el **Déficit de Presión de Vapor (VPD)** calculado con la ecuación de Tetens [8], [29], y un índice de sequía por periodo guardado en EEPROM;
- alertaba **solo en sitio**, sin ninguna red de comunicaciones: LCD 16x2, semáforo de LEDs y un buzzer en paralelo con el LED rojo;
- usaba un muestreo no bloqueante con temporizadores basados en `millis()` y un menú de dos pulsadores.

La restricción central del Challenge #1 fue **no usar redes de comunicación**. En su trabajo futuro se propuso agregar "conectividad opcional" como una capa adicional, sin que la alerta local dependiera de ella. El Challenge #2 retoma justo esa idea.

## 2. Qué pide el Challenge #2 de nuevo

| Requisito del Challenge #2 | Situación en el Challenge #1 | Respuesta en el Challenge #2 |
|---|---|---|
| Medición desde una ISR o un hilo distinto al principal | Muestreo en el `loop()` con temporizadores de software | ISR de reloj (`FspTimer` a 1 kHz), ISR de eco (D3), ISR de luz (D6) e ISR de pulsadores |
| Alarma física y variables en tiempo real en el dispositivo | Sí: LCD, LEDs y buzzer | Se conserva: LCD, semáforo y LED rojo de alarma |
| Tablero de control en un servidor web embebido | No existía | Servidor HTTP en el puerto 80 del UNO R4 WiFi; la página vive en la flash |
| Acceso restringido a la WLAN de la zona | No aplicaba | Solo responde en la WLAN a la que se une el nodo, o en su propio punto de acceso `AERIS-XXXX` |
| Valor actual, histórico reciente y notificaciones | Solo en el LCD y con promedios por periodo | `GET /data`, `GET /history` (anillo de 160 registros) y lista de alertas en el tablero |
| Desactivar la alarma física desde el tablero | No aplicaba | `GET /alarmoff` y `GET /alarmon` |
| Sin MQTT | No aplicaba | HTTP directo al nodo, sin broker |

## 3. Qué se heredó del Challenge #1

| Elemento | Cómo se reutilizó |
|---|---|
| Juego de sensores (AJ-SR04M, BME280, TCS230) y asignación de pines | Se mantuvo prácticamente igual: TRIG D2, ECHO D3, TCS en D4, D5, D6 y D13, LEDs D7–D9, pulsadores D11–D12, I2C para BME280 y LCD |
| Fusión por variación respecto a una línea base | Mismo principio: sin línea base guardada no hay juicio de riesgo |
| Pesos del índice (nivel 0,4; temperatura, humedad y luz 0,2) | Se conservaron. Su justificación (analogía con los dos ejes del IVH del IDEAM [6]) sigue en [[08-Lógica de Fusión y Alertas]] |
| VPD como fundamento físico de la demanda evaporativa | Se conservó con los mismos umbrales de 1,2 kPa y 2,5 kPa |
| Índice de sequía por periodo en EEPROM | Se conservó: 4 semanas resumidas y alerta de largo plazo tras dos semanas seguidas en alto |
| Menú de dos pulsadores con pulsación corta y larga | Se conservó y se amplió con opciones de red |
| Integración incremental como estrategia de pruebas | Se volvió a aplicar en [[12-Configuración Experimental y Resultados]] |

## 4. Qué cambió y por qué

| Cambio | Motivo |
|---|---|
| UNO R3 → **UNO R4 WiFi** | El enunciado pide un servidor web embebido. El R4 WiFi trae radio Wi-Fi integrada y un microcontrolador más amplio (Renesas RA4M1, Cortex-M4 a 48 MHz, 32 KB de SRAM frente a 2 KB) [9], [10]. Esto también resuelve el agotamiento de SRAM documentado en el Challenge #1 |
| `millis()` en el loop → **interrupciones** | Requisito del enunciado. Además evita que el servidor HTTP retrase la medición del eco |
| Loop único → **tareas cooperativas** (red cada 2 ms, sensores cada 5 ms) | La radio y el bus I2C no se pueden llamar desde una ISR. La ISR solo marca eventos y el trabajo pesado se hace por turnos |
| Histórico de 4 promedios → **4 semanas + anillo de 160 registros** | El tablero necesita un histórico reciente con registros individuales |
| Sin hora absoluta → **hora por NTP** si hay salida a internet | Las filas del histórico llevan marca de tiempo. Si no hay NTP, se marcan con el tiempo desde el encendido |
| Solo alerta local → **alerta local + tablero** | La alerta local sigue funcionando aunque no haya ningún navegador conectado: la conectividad es una capa adicional, no una dependencia |
| Buzzer → **LED rojo como alarma física** | ⚠️ Ver la recomendación de [[05-Diseño de Hardware]]: reincorporar el buzzer en paralelo con D9 |

## 5. Lecciones del Challenge #1 aplicadas

- **Ninguna decisión de seguridad depende solo de un promedio.** El atajo de emergencia por descenso de nivel se mantiene por encima del score ponderado.
- **La línea base es responsabilidad del operador.** Ahora también se puede guardar desde el tablero (`/savebase`), no solo desde el menú.
- **La concurrencia cooperativa es un requisito funcional, no una mejora estética.** En el Challenge #2 se llevó más lejos: interrupciones para capturar eventos y tareas por turnos para procesarlos.
- **El alcance se declara con precisión.** Igual que en el Challenge #1, el sistema indica condiciones compatibles con mayor riesgo de sequía; no declara sequía meteorológica ni reemplaza la red del IDEAM.

## 6. Trabajo futuro del Challenge #1 que este challenge atiende

| Trabajo futuro propuesto en el Challenge #1 | Estado en el Challenge #2 |
|---|---|
| Conectividad opcional sin volver dependiente la alerta local | **Atendido** con el servidor embebido en la WLAN |
| Reloj de tiempo real para marcar los registros | **Parcial**: hora por NTP cuando hay internet; no hay RTC con pila |
| Ampliar el histórico con registros individuales | **Atendido**: anillo de 160 registros en EEPROM |
| Microcontrolador con más memoria | **Atendido**: UNO R4 WiFi |
| Calibración metrológica contra instrumentos de referencia | **Pendiente** |
| Piranómetro calibrado | **Pendiente**: la luz sigue siendo un índice (lux aproximados) |
| Autonomía energética con panel solar | **Pendiente** |
| Carcasa impresa en 3D y protección ambiental | ⚠️ PENDIENTE: indicar qué carcasa se usó en el Challenge #2 |