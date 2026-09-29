Esta página documenta la selección de componentes, el esquemático de interconexión, el mapa de pines, la alimentación y el montaje físico del prototipo.

---

## 1. Selección de componentes

### 1.1 Inventario

| Componente | Función | Interfaz |
|---|---|---|
| Arduino UNO R4 WiFi | Procesamiento, servidor web y radio Wi-Fi | — |
| BME280 | Temperatura, humedad relativa y presión | I2C (0x76 o 0x77) |
| AJ-SR04M | Nivel de agua por tiempo de vuelo | TRIG / ECHO (modo compatible con HC-SR04) |
| TCS230 | Índice de luminosidad como proxy de radiación | Frecuencia de pulsos |
| LCD 16x2 con expansor PCF8574 | Variables en tiempo real y menú | I2C (0x27) |
| LED verde, amarillo y rojo | Semáforo de riesgo; el rojo es la alarma física | Digital |
| Matriz LED 12x8 (integrada en el UNO R4 WiFi) | Indicador de estado general del nodo | Interna |
| 2 pulsadores | Navegación del menú y configuración | Digital con pull-up interno |
| Resistencias de 220 Ω | Limitación de corriente de los LEDs | — |

> ⚠️ PENDIENTE: si se reincorpora el buzzer (recomendado, ver sección 6), agregarlo a la tabla.

### 1.2 Criterios de selección

**Microcontrolador.** El enunciado prohíbe computadores de placa única como Raspberry Pi y pide un servidor web embebido. El **Arduino UNO R4 WiFi** reúne en una sola placa el microcontrolador Renesas RA4M1 (Arm Cortex-M4 a 48 MHz, 256 KB de flash, 32 KB de SRAM y 8 KB de memoria de datos usada como EEPROM) y un módulo ESP32-S3 que actúa como radio Wi-Fi [9], [10]. Además conserva el formato y los niveles de 5 V del UNO R3 usado en el Challenge #1, así que los sensores se reutilizaron sin cambiar el cableado.

**Sensores.** Se conservaron los del Challenge #1 porque ya estaban caracterizados: el BME280 integra tres variables en I2C [11], el AJ-SR04M mide nivel sin contacto con el agua y el TCS230 entrega la luz como frecuencia, sin depender del conversor analógico [12].

**Notificación in situ.** El LCD muestra los valores numéricos y el semáforo muestra el estado de un vistazo. La matriz LED integrada muestra un símbolo de verificación cuando Wi-Fi, sensores y servidor están bien, sin usar pines adicionales.

## 2. Esquemático de interconexión

```mermaid
flowchart TB
  subgraph uno [UNO R4 WiFi]
    D2["D2 TRIG"]
    D3["D3 ECHO IRQ"]
    D4["D4 TCS S2"]
    D5["D5 TCS S3"]
    D6["D6 TCS OUT IRQ"]
    D7["D7 LED verde"]
    D8["D8 LED amarillo"]
    D9["D9 LED rojo alarma"]
    D11["D11 BTN1 IRQ"]
    D12["D12 BTN2 IRQ"]
    D13["D13 TCS S1"]
    SDA["SDA I2C"]
    SCL["SCL I2C"]
    V5["5 V"]
    GND["GND"]
  end
  AJ["AJ-SR04M\nVCC 5 V, R19 abierto"]
  TCS["TCS230"]
  BME["BME280 0x76 o 0x77"]
  LCD["LCD 16x2 0x27"]
  LV["LED verde"]
  LA["LED amarillo"]
  LR["LED rojo"]
  B1["Pulsador 1 a GND"]
  B2["Pulsador 2 a GND"]
  D2 --> AJ
  D3 --> AJ
  V5 --> AJ
  GND --> AJ
  D13 --> TCS
  D4 --> TCS
  D5 --> TCS
  D6 --> TCS
  V5 --> TCS
  SDA --> BME
  SCL --> BME
  SDA --> LCD
  SCL --> LCD
  D7 --> LV
  D8 --> LA
  D9 --> LR
  D11 --> B1
  D12 --> B2
```

> ⚠️ PENDIENTE: insertar aquí la **imagen del esquemático** hecha en Fritzing, Wokwi, KiCad o Tinkercad (`![Esquemático](URL de la imagen)`). Para subir una imagen a la wiki: arrastrarla al editor de la página. La rúbrica pide esquemáticos de interconexión y el diagrama de arriba no reemplaza un esquemático.

## 3. Mapa de pines

| Señal | Pin | Modo | Notas |
|---|---|---|---|
| TRIG del AJ-SR04M | D2 | Salida | Pulso en alto de 20 µs |
| ECHO del AJ-SR04M | D3 | Entrada, interrupción `CHANGE` | La ISR solo anota `micros()` |
| TCS230 S2 | D4 | Salida | Selección de filtro junto con S3 |
| TCS230 S3 | D5 | Salida | En el arranque, S2 en alto y S3 en bajo |
| TCS230 OUT | D6 | Entrada, interrupción solo mientras mide | La frecuencia es continua; la ISR se desconecta al terminar cada medida |
| LED verde | D7 | Salida | Riesgo bajo |
| LED amarillo | D8 | Salida | Riesgo medio o VPD ≥ 1,2 kPa |
| LED rojo (alarma) | D9 | Salida | Riesgo alto o VPD ≥ 2,5 kPa. El tablero puede forzarlo a bajo |
| BTN1 | D11 | Entrada con pull-up, interrupción | Pulsación corta avanza, larga (600 ms) entra |
| BTN2 | D12 | Entrada con pull-up, interrupción | Vuelve. BTN1 + BTN2 durante 4 s borran la credencial Wi-Fi |
| TCS230 S1 | D13 | Salida | Escala de frecuencia, en bajo al arrancar |
| BME280 y LCD | SDA, SCL | I2C compartido | LCD en 0x27; el BME280 se busca en 0x76 y luego en 0x77 |
| Serial | D0, D1 | Reservados | Monitor serial a 9600 baudios |

Los pulsadores usan la resistencia de pull-up interna del microcontrolador y van a GND; no llevan resistencia externa.

## 4. Alimentación

| Elemento | Tensión | Observación |
|---|---|---|
| UNO R4 WiFi | USB-C a 5 V o conector de alimentación | ⚠️ PENDIENTE: indicar la fuente usada en las pruebas (USB del PC, cargador o batería) |
| AJ-SR04M | 5 V | Modo de pulso compatible con HC-SR04 (R19 abierto) |
| TCS230, LCD | 5 V | |
| BME280 | ⚠️ PENDIENTE: confirmar si el módulo tiene regulador y se alimentó a 5 V o a 3,3 V | |

> ⚠️ PENDIENTE: medir o estimar el consumo del nodo (mA) con el Wi-Fi activo. Sirve para la sección de escalabilidad y para justificar un panel solar como trabajo futuro.

## 5. Criterios de diseño eléctrico

- **Bus I2C compartido.** El BME280 y el LCD comparten SDA y SCL y se distinguen por dirección. Así se ahorran pines.
- **Interrupciones en los pines de tiempo crítico.** El eco (D3), la luz (D6) y los pulsadores (D11, D12) usan pines con interrupción externa del RA4M1.
- **Zona ciega del ultrasonido.** Las lecturas por debajo de 20 cm y por encima de 400 cm se descartan. El sensor debe montarse con línea de vista al agua y a más de 20 cm de la superficie.
- **Sin RTC.** La hora se obtiene por NTP [15] cuando hay salida a internet.

## 6. Recomendación: reincorporar el buzzer

En el Challenge #1 la alarma física era doble: LED rojo y buzzer en paralelo en D9. En el Challenge #2 solo queda el LED rojo. Reincorporar un **buzzer activo en paralelo con el LED rojo en D9**:

- no requiere cambiar el firmware;
- hace que el botón **Apagar alarma** del tablero (`/alarmoff`) silencie también el buzzer, lo que demuestra mejor el requisito de "desactivar alarmas físicas";
- mantiene la regla del Challenge #1: el sonido solo aparece en la condición crítica, para evitar la fatiga de alarma.

> ⚠️ PENDIENTE: decidir con el equipo. Si se agrega, actualizar la tabla de inventario, el esquemático y la prueba P9 de [[12-Configuración Experimental y Resultados]].

## 7. Construcción física

> - Reutilizamos la misma carcasa y el mismo contenedor que se mostró en el challenge #1
> - Los LCD y Pulsadores se mantienen en el mismo lugar de lo que se presentó en el challenge #1

<img src="https://github.com/user-attachments/assets/1376c7ad-2f8f-4a67-9713-91a8080546b3" width="700" alt="Vista General del cableado por dentro del contenedor"/>

*Figura 1. Vista general del cableado por dentro del contenedor*

- Como se puede observar en la imagen, se puede observar el sistema embebido, los sensores, cableado y una protoboard que son usados para este challenge.

<img src="https://github.com/user-attachments/assets/548fa221-39e3-406b-bb50-f0cddf80ebcd" width="700" alt="Nodo funcional con el tablero"/>

*Figura 2. Captura de pantalla con el nodo funcional y su respectivo tablero desde un celular*

- En la captura de pantalla, se puede observar su menu, donde se puede acceder a diferentes funciones de la página. La captura muestra el dash principal, donde se pueden ver los resultados que miden los sensores.