## 1. Roles, actividades y contribuciones del equipo

### Esteban Sequeda

**Rol principal:** desarrollo del firmware, del servidor embebido y del tablero.

**Actividades:**
- Migración del firmware del Challenge #1 al Arduino UNO R4 WiFi.
- Implementación de las interrupciones, el reloj de tareas y las tareas cooperativas.
- Implementación del servidor HTTP, el tablero de control, el portal Wi-Fi y el histórico en EEPROM.
- Documentación del software, los diagramas UML, el servidor web y los anexos.

### Santiago Pulido

**Rol principal:** fundamentación, lógica de fusión y modelo de negocio.

**Actividades:**
- Contexto hídrico, restricciones de diseño y estándares de ingeniería.
- Fundamentación de la lógica de fusión, del VPD y de los umbrales.
- Modelo de negocio, conclusiones, referencias y actas de reunión.

### Santiago Escobar

**Rol principal:** arquitectura, hardware, validación e integración de la documentación.

**Actividades:**
- Arquitectura del sistema y diseño de hardware.
- Ejecución del protocolo de pruebas y análisis de resultados.
- Autoevaluación, problemas y soluciones, relación con el Challenge #1 y estructura general de la wiki.

### Actividades conjuntas

- Montaje y pruebas del prototipo.
- Revisión cruzada de la wiki.
- Producción del video demostrativo.

### Matriz de responsabilidades

| Actividad | Responsable | Apoyo |
|---|---|---|
| Firmware, ISR y tareas | Esteban Sequeda | |
| Servidor web y tablero | Esteban Sequeda | |
| Arquitectura y hardware | Santiago Escobar | |
| Lógica de fusión y umbrales | Santiago Pulido | |
| Protocolo de pruebas y resultados | Santiago Escobar | Equipo completo |
| Contexto, restricciones y estándares | Santiago Pulido | |
| Modelo de negocio | Santiago Pulido | |
| Documentación de software y UML | Esteban Sequeda | |
| Video demostrativo | Equipo completo | |

## 2. Código fuente

| Archivo | Papel |
|---|---|
| `firmware/MonitorHidrico_LOCAL/MonitorHidrico_LOCAL.ino` | Firmware del nodo |
| `firmware/MonitorHidrico_LOCAL/dashboard.html` | Fuente legible del tablero |
| `firmware/MonitorHidrico_LOCAL/dashboard_page.h` | El mismo tablero como cadena `AERIS_PAGE` en la flash |
| `docs/DOCUMENTACION_VERSION_LOCAL.md` | Documentación técnica ampliada: rutas, JSON, Wi-Fi, EEPROM y fórmulas |

Enlace: https://github.com/DrearSanti/IoT-Challenge-2/tree/main/firmware/MonitorHidrico_LOCAL

### 2.1 Compilar y cargar

1. Instalar Arduino IDE 2.x y el core **Arduino UNO R4 Boards**.
2. Instalar las librerías de [[06-Diseño de Software]].
3. Abrir la carpeta del `.ino` (para que el IDE vea `dashboard_page.h` al lado).
4. Seleccionar **Arduino UNO R4 WiFi** y el puerto, y cargar.
5. Si se modifica `dashboard.html`, volver a copiarlo dentro de la cadena `AERIS_PAGE` de `dashboard_page.h` antes de cargar.
6. En el primer arranque, conectarse al AP `AERIS-XXXX`, abrir `http://192.168.4.1/wifi` y guardar la red de la zona.
7. El LCD muestra la IP del nodo. Abrirla desde un equipo de esa misma WLAN.

## 3. Umbrales del firmware

| Parámetro | Valor |
|---|---|
| Distancia útil | 20–400 cm |
| Muestras por ráfaga | 3, separadas 70 ms |
| Suavizado | α = 0,30 |
| Salto rechazado | 80 cm (se acepta a la segunda vez) |
| Período de distancia / clima y luz | 350 ms / 2 s |
| Pesos del score | nivel 0,4; temperatura 0,2; humedad 0,2; luz 0,2 |
| Normalización (valor que vale 1) | nivel 1,0 cm; temperatura 6 °C; humedad 20 puntos; luz 300 |
| Alerta / crítico | score 0,3 / 0,6 |
| Atajo de emergencia | descenso de nivel > 0,8 cm → ALTO |
| VPD amarillo / rojo | 1,2 kPa / 2,5 kPa |
| Anillo de EEPROM | 160 registros |
| Intervalo automático inicial | 360 min |

## 4. Video demostrativo

https://youtu.be/ieqwXuYQhME

## 4.1 Actas de reunión

Las actas de las reuniones del equipo (17, 24 y 28 de septiembre de 2026) están en el repositorio, en la carpeta `docs/`:

- 📄 [Actas de reunión del Challenge #2 (PDF)](https://github.com/DrearSanti/IoT-Challenge-2/blob/main/docs/Actas_Reuniones_Challenge2.pdf)

## 5. Material complementario

- Wiki del Challenge #1: https://github.com/DrearSanti/IoT-Challenge-1/wiki
- Archivo `.zip` con los archivos adicionales, entregado en Teams