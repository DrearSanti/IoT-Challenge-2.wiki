# 04 - Arquitectura del Sistema

Esta página describe cómo está organizado el prototipo: sus bloques de hardware y software, cómo fluye la información y qué criterios justifican esa organización.

---

## 1. Visión general

El nodo sigue los cuatro módulos básicos de un sistema IoT que describen Terán, Aranda, Carrillo, Méndez y Parra: **sensado**, **sistema embebido** (interfaz y procesamiento), **comunicación de datos** y **analítica de datos** [5]. En su artículo, la adquisición y el servidor central son equipos distintos. En AERIS los cuatro módulos viven en el **mismo Arduino UNO R4 WiFi**: el microcontrolador mide, calcula el riesgo, guarda el histórico y además es el servidor web que entrega el tablero. Es un diseño de **analítica en el borde**, que es lo que pide el enunciado.

| Módulo IoT [5] | Implementación en AERIS |
|---|---|
| Sensado | AJ-SR04M (nivel), BME280 (temperatura, humedad, presión), TCS230 (luz) |
| Sistema embebido | Renesas RA4M1 del UNO R4 WiFi: interrupciones, tareas cooperativas, EEPROM |
| Comunicación | Radio Wi-Fi del UNO (IEEE 802.11 [13]) en modo estación o punto de acceso; HTTP/1.1 en el puerto 80 [14] |
| Analítica | Índice de riesgo por variación, VPD y sequía por periodo calculados en el nodo; el tablero solo los muestra |

Esta organización también encaja con la vista de dominios de la arquitectura de referencia IoT de ISO/IEC 30141 [18]: dominio de detección y control (sensores y actuadores), dominio de operación y gestión (firmware del nodo) y dominio de usuario (navegador de la autoridad).

## 2. Capas funcionales

| Capa | Función | Componentes |
|---|---|---|
| Sensado | Captar las magnitudes físicas | AJ-SR04M, BME280, TCS230 |
| Procesamiento | Medición por interrupción, fusión y persistencia | UNO R4 WiFi (RA4M1), EEPROM |
| Notificación in situ | Mostrar el estado en el propio dispositivo | LCD 16x2 I2C, LEDs verde, amarillo y rojo, matriz LED 12x8 |
| Interacción local | Menú y configuración junto al nodo | Pulsadores BTN1 y BTN2 |
| Comunicación y tablero | Entregar el tablero y recibir órdenes | Radio Wi-Fi, servidor HTTP, página en flash, navegador |

## 3. Arquitectura de hardware

```mermaid
flowchart LR
  subgraph sensores [Sensado]
    AJ["AJ-SR04M\nTRIG D2 / ECHO D3"]
    BME["BME280\nI2C"]
    TCS["TCS230\nS1 D13 S2 D4 S3 D5 OUT D6"]
  end
  subgraph nodo [UNO R4 WiFi]
    MCU["RA4M1\nISR + tareas"]
    RADIO["Radio Wi-Fi\nSTA o AP"]
    MEM["EEPROM"]
    MAT["Matriz 12x8"]
  end
  subgraph aviso [Aviso in situ]
    LCD["LCD 16x2 I2C 0x27"]
    LED["LEDs D7 D8 D9"]
    BTN["BTN1 D11 / BTN2 D12"]
  end
  NAV["Navegador en la WLAN"]
  AJ --> MCU
  BME --> MCU
  TCS --> MCU
  MCU --> LCD
  MCU --> LED
  BTN --> MCU
  MCU --> MEM
  MCU --> MAT
  MCU --> RADIO
  RADIO <--> NAV
```

El detalle eléctrico está en [[05-Diseño de Hardware]].

## 4. Arquitectura de software

```mermaid
flowchart TB
  ISR["Interrupciones\nisrReloj, isrEcho, isrLuz, isrBtn1, isrBtn2"]
  LOOP["loop\nconsume los avisos del temporizador"]
  RED["Tarea de red\ngestionarWiFi + atenderServidorWeb"]
  SEN["Tarea de sensores\ntareaSensores"]
  FUS["Fusión\nVPD, evaporación, evaluarRiesgo, LEDs"]
  HTTP["Servidor HTTP\n/data /history /measure /alarmoff"]
  PAG["Página en flash\ndashboard.html"]
  ISR --> LOOP
  LOOP --> RED
  LOOP --> SEN
  SEN --> FUS
  RED --> HTTP
  HTTP --> PAG
```

`loop()` no mide ni dibuja. El temporizador de 1 kHz deja dos avisos: cada 2 ms se atiende la red y cada 5 ms los sensores. Las ISR de eco y de luz solo guardan el instante del flanco (`micros()`); el cálculo se hace después, en la tarea de sensores. El detalle de cada módulo está en [[06-Diseño de Software]] y los diagramas UML en [[07-Diagramas UML]].

## 5. Flujo de información

1. **Captura (ISR).** Las interrupciones anotan los flancos del eco ultrasónico y del pulso de luz, y encolan las pulsaciones.
2. **Procesamiento (tarea de sensores).** Se calcula la distancia con mediana de 3 muestras y suavizado, se lee el BME280 y se convierte el pulso de luz a lux aproximados.
3. **Fusión.** Se calculan el VPD, la probabilidad de evaporación y el score de riesgo respecto a la línea base ([[08-Lógica de Fusión y Alertas]]).
4. **Aviso in situ.** El semáforo de LEDs y el LCD se actualizan de inmediato, haya o no un navegador conectado.
5. **Persistencia.** Cada cierto intervalo (0, 15, 60 o 360 min) se guarda un registro en el anillo de la EEPROM.
6. **Tablero (tarea de red).** El navegador pide `/data` y `/history` cada 10 s. Desde el tablero se puede medir, guardar la línea base y apagar la alarma ([[09-Servidor Web y Tablero de Control]]).

## 6. Criterios de diseño

1. **La ISR anota y la tarea calcula.** El flanco se guarda en la interrupción y el cálculo vuelve a la tarea. Así el ancho del eco no depende de lo que esté haciendo el servidor HTTP.
2. **Nada pesado dentro de una interrupción.** Wi-Fi, I2C, LCD y EEPROM nunca se llaman desde una ISR.
3. **Cada tarea avanza un tramo y regresa.** Distancia, luz, histórico y página web avanzan por estados. Un cliente HTTP no congela los botones ni la medición.
4. **La fusión exige línea base.** Sin línea base el estado es `SIN BASE` y el score es 0, para que una lectura suelta no dispare una alarma de sequía.
5. **La alerta local no depende de la red.** Si la WLAN se cae, el LCD y los LEDs siguen funcionando.
6. **La alarma física se puede callar sin ocultar el dato.** `/alarmoff` apaga el LED rojo, pero el score y el estado siguen visibles en el tablero.
7. **La credencial Wi-Fi no va en el código.** Se guarda en EEPROM. Si no hay red disponible, el nodo abre su propio punto de acceso.
8. **La hora es opcional para guardar.** Si NTP no responde, el registro usa segundos desde el encendido y se marca como relativo.

## 7. Justificación de la arquitectura

Poner los cuatro módulos IoT en un solo nodo responde a tres restricciones del enunciado: el tablero debe estar **embebido** en el microcontrolador, el acceso debe limitarse a la **WLAN de la zona** y **no se permite MQTT**. Un servidor externo o un broker agregarían un punto de falla y un costo que la comunidad tendría que sostener. La contrapartida es que cada nodo es independiente: varios reservorios son varios nodos, cada uno con su IP, sin una base de datos común (ver [[03-Restricciones de Diseño]]).