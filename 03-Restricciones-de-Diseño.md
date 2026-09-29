# 03 - Restricciones de Diseño

Presentamos las decisiones técnicas de cada restricción que se agrupan en seis dimensiones.

---

## 1. Restricciones técnicas

| Restricción | Origen | Decisión en el diseño |
|---|---|---|
| Microcontrolador, no computador de placa única (no Raspberry Pi) | Enunciado | Arduino UNO R4 WiFi (Renesas RA4M1 + radio Wi-Fi) [9] |
| La medición debe ejecutarse desde una ISR o un hilo distinto al principal | Enunciado | ISR de reloj (`FspTimer` a 1 kHz), de eco (D3), de luz (D6) y de pulsadores. No hay hilos: Wi-Fi, I2C, LCD y EEPROM se atienden en tareas cooperativas fuera de la ISR |
| Alarma física y variables en tiempo real en el dispositivo | Enunciado | LEDs en D7, D8 y D9 (el rojo es la alarma) y LCD 16x2 por I2C |
| Tablero en un servidor web embebido en la WLAN de la zona | Enunciado | `WiFiServer` en el puerto 80; la página va en la flash del microcontrolador |
| Acceso restringido a dispositivos autorizados y conectados a la WLAN | Enunciado | Solo quien está en la WLAN alcanza la IP del nodo. La autorización por dispositivo queda parcial (ver [[09-Servidor Web y Tablero de Control]]) |
| No usar MQTT | Enunciado | HTTP directo entre el navegador y el nodo |
| Desactivar alarmas físicas desde el tablero | Enunciado | `GET /alarmoff` y `GET /alarmon` |
| La radio y el I2C no pueden usarse desde una ISR | Arquitectura del RA4M1 y de las librerías | La ISR solo anota eventos; el trabajo pesado va en tareas |
| Memoria no volátil limitada (8 KB de EEPROM) | UNO R4 WiFi [9] | Anillo de 160 registros + 4 semanas resumidas |
| Hasta dos navegadores a la vez | Diseño del servidor | Dos ranuras HTTP atendidas por turnos |
| Zona ciega del ultrasonido (20 cm) | AJ-SR04M | Se descartan lecturas fuera de 20–400 cm |
| Sin piranómetro calibrado | Costo y disponibilidad | La radiación se aproxima con el TCS230 (lux aproximados, no W/m²) |
| Sin RTC con pila | Formato de la placa | Hora por NTP si hay internet; si no, tiempo desde el encendido |

## 2. Restricciones económicas

El nodo reutiliza los módulos del Challenge #1 (BME280, AJ-SR04M, TCS230, LCD, LEDs y pulsadores). La única compra nueva es el Arduino UNO R4 WiFi. No hay costos de plataforma, suscripción ni SIM: el costo recurrente es la energía.

| Componente | Cantidad | Costo aproximado (COP) |
|---|---|---|
| Arduino UNO R4 WiFi | 1 | $ 80.000 |
| BME280 | 1 | $ 24.000 |
| AJ-SR04M | 1 | $ 35.000 |
| TCS230 | 1 | $ 29.000 |
| LCD 16x2 con I2C | 1 | $ 21.000 |
| LEDs, resistencias, pulsadores, cables, protoboard | — | $ 65.000|
| **Total** | $ 254.000 |

## 3. Restricciones regulatorias y de seguridad

- **Uso de los datos.** El nodo es una herramienta comunitaria de alerta temprana, no un instrumento oficial. Sus datos no reemplazan la red de referencia del IDEAM para declaratorias de emergencia ni decisiones administrativas, y no tiene certificación metrológica.
- **Alineación metodológica.** La lógica de fusión sigue la estructura del Índice de Vulnerabilidad al Desabastecimiento Hídrico del IDEAM [6] como analogía de diseño, no como cumplimiento normativo.
- **Marco institucional.** El sistema se entiende como complemento a los planes de contingencia de la Gobernación de Cundinamarca [4].
- **Espectro radioeléctrico.** La radio opera en la banda de 2,4 GHz (IEEE 802.11 [13]), de uso libre en Colombia bajo la reglamentación de la Agencia Nacional del Espectro. No requiere licencia.
- **Datos personales.** El nodo no recolecta datos personales: solo variables ambientales y la dirección IP de los clientes en la sesión.
- **Acceso.** La única barrera es la clave de la WLAN; el punto de acceso de respaldo `AERIS-XXXX` es una red abierta y cualquier equipo dentro de la red puede ver el tablero y apagar la alarma

## 4. Restricciones de espacio y energía

- El nodo cabe en una mesa de laboratorio o en un poste corto junto al reservorio.
- El ultrasonido necesita línea de vista al agua y quedar a más de 20 cm de la superficie.
- El BME280 debe quedar expuesto al aire pero protegido de la lluvia y del sol directo; el TCS230 debe mirar al cielo.
- La cobertura Wi-Fi debe llegar al punto de medición; si no llega, el nodo abre su propio AP y la autoridad debe acercarse.

## 5. Restricciones de escalabilidad

Un nodo atiende un punto. Varios reservorios son varios nodos, cada uno con su IP en la misma WLAN, por lo que no comparten base de datos y el tablero de cada nodo muestra solo su punto, el servidor atiende como máximo dos navegadores a la vez.

Esto es consecuencia directa de las restricciones propuestas (servidor embebido, sin MQTT, solo en la WLAN).

## 6. Restricciones de tiempo

- **Del fenómeno frente al reto.** Una sequía se desarrolla en semanas o meses; sin embargo el reto dura pocas semanas, por lo que el índice de sequía por periodo usa semanas completas, así se demuestra el historial con el menú y con la simulación, siendo igual que en el Challenge #1.
- **Del firmware.** La distancia se mide cada 350 ms, el clima y la luz cada 2 s y el tablero se actualiza cada 10 s, entonces una alerta aparece en el tablero con un retraso máximo cercano a 10 s; en sitio, casi de inmediato.

## 7. Síntesis

| Dimensión | Restricción dominante | Consecuencia principal |
|---|---|---|
| Técnica | Medición en ISR y servidor embebido sin MQTT | Interrupciones + tareas cooperativas + HTTP en el nodo |
| Económica | Bajo costo | Reutilización de los sensores del Challenge #1 |
| Regulatoria | Datos no oficiales | Alertas indicativas, complementarias al IDEAM |
| Espacio | Exposición diferente para cada sensor | Ubicación cuidadosa de cada transductor |
| Escalabilidad | Un nodo, un punto | Varios nodos independientes |
| Tiempo | Fenómeno lento, reto corto | Validación de largo plazo por simulación |
