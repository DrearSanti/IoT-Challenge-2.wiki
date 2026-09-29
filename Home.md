# Challenge #2 – AERIS: Nodo IoT con Tablero de Control Embebido para Alerta Temprana por Escasez Hídrica

## Introducción

En este challenge se diseñó, desarrolló e implementó un prototipo funcional de un sistema IoT de bajo costo que monitorea la disponibilidad de agua en un punto crítico de almacenamiento de la región Sabana Centro (Cundinamarca) y alerta a la comunidad y a las autoridades locales ante condiciones de desabastecimiento o sequía.

El proyecto parte del prototipo del [Challenge #1](https://github.com/DrearSanti/IoT-Challenge-1/wiki), un nodo autónomo que medía nivel de agua y variables meteorológicas y alertaba únicamente en sitio. El Challenge #2 conserva esa base de sensado y de fusión de señales, y le agrega dos capacidades nuevas que exige el enunciado:

1. **La medición se ejecuta desde rutinas de servicio de interrupción (ISR)**, separada del hilo principal.
2. **Un tablero de control alojado en un servidor web embebido** dentro del propio microcontrolador (Arduino UNO R4 WiFi), accesible solo desde la WLAN de la zona, sin MQTT.

El nodo, llamado **AERIS**, mide nivel de agua por ultrasonido, temperatura, humedad relativa y presión atmosférica, y un índice de luminosidad como proxy de radiación solar. Con estas variables calcula el Déficit de Presión de Vapor (VPD) y un índice de riesgo compuesto. El resultado se presenta en sitio (LCD, semáforo de LEDs y alarma roja) y en el tablero web. Desde el tablero se puede consultar el valor actual y el histórico reciente, recibir notificaciones y **apagar la alarma física**.

## Objetivos

### Objetivo general

Diseñar, implementar y validar un prototipo IoT de bajo costo que mida y analice en tiempo real el nivel de agua, la demanda evaporativa y las variables meteorológicas de un punto de almacenamiento, fusione esas señales para generar alertas válidas y las notifique en sitio y en un tablero de control embebido, accesible solo desde la WLAN de la zona.

### Objetivos específicos

- Migrar la plataforma del Challenge #1 a un microcontrolador con conectividad Wi-Fi integrada (Arduino UNO R4 WiFi), sin usar computadores de placa única.
- Ejecutar la medición de tiempo crítico (eco ultrasónico, pulso de luz, pulsadores y reloj de tareas) desde rutinas de interrupción.
- Reutilizar y extender la lógica de fusión del Challenge #1: índice de riesgo por variación, VPD e índice de sequía por periodo.
- Implementar un servidor HTTP embebido que sirva el tablero desde la memoria flash del microcontrolador.
- Permitir desde el tablero la consulta del valor actual y del histórico, la medición manual y la desactivación de la alarma física.
- Restringir el acceso al tablero a dispositivos conectados a la WLAN de la zona, con un punto de acceso propio como respaldo.
- Validar el prototipo con un protocolo de pruebas documentado.

## Arquitectura en una mirada

```mermaid
flowchart LR
    subgraph S["Sensado"]
        AJ["AJ-SR04M · nivel"]
        BME["BME280 · T, HR, P"]
        TCS["TCS230 · luz"]
    end
    subgraph N["Arduino UNO R4 WiFi"]
        ISR["ISR: reloj, eco, luz, botones"]
        FUS["Fusión: score, VPD, sequía"]
        MEM[("EEPROM: histórico")]
        WEB["Servidor HTTP :80"]
    end
    subgraph A["Aviso in situ"]
        LCD["LCD 16x2"]
        LED["Semáforo LED + alarma roja"]
    end
    NAV["Navegador en la WLAN\nPC o celular"]
    S --> ISR --> FUS
    FUS --> MEM
    FUS --> A
    FUS --> WEB
    WEB <--> NAV
```

El detalle está en [[04-Arquitectura del Sistema]].

## Estructura de la documentación

| Página | Contenido |
|---|---|
| [[01-Del Challenge 1 al Challenge 2]] | Resumen del Challenge #1 y qué se heredó, qué cambió y por qué |
| [[02-Contexto y Justificación]] | Motivación, contexto hídrico y justificación |
| [[03-Restricciones de Diseño]] | Restricciones técnicas, económicas, regulatorias, de espacio, escalabilidad y tiempo |
| [[04-Arquitectura del Sistema]] | Diagramas de bloques de hardware y software, criterios de diseño |
| [[05-Diseño de Hardware]] | Componentes, esquemático, pines, alimentación y montaje |
| [[06-Diseño de Software]] | Módulos del firmware, interrupciones y tareas cooperativas |
| [[07-Diagramas UML]] | Casos de uso, estructura, estados, secuencias y actividades |
| [[08-Lógica de Fusión y Alertas]] | Índice de riesgo, VPD, sequía por periodo y umbrales |
| [[09-Servidor Web y Tablero de Control]] | Servidor HTTP embebido, rutas, acceso restringido y tablero |
| [[10-Estándares de Ingeniería]] | Normas y estándares aplicados |
| [[11-Modelo de Negocio]] | Propuesta de valor, clientes, costos y sostenibilidad |
| [[12-Configuración Experimental y Resultados]] | Montaje, protocolo, resultados y análisis |
| [[13-Autoevaluación]] | Autoevaluación del protocolo de pruebas |
| [[14-Problemas y Soluciones]] | Retos del desarrollo y cómo se resolvieron |
| [[15-Conclusiones y Trabajo Futuro]] | Conclusiones, retos y trabajo futuro |
| [[16-Uso de IA]] | Declaración del uso de herramientas de IA |
| [[17-Anexos]] | Código fuente, rutas, memoria, roles del equipo y video |
| [[18-Referencias]] | Referencias en formato IEEE |

## Código fuente

El firmware del nodo y el tablero embebido están en https://github.com/DrearSanti/IoT-Challenge-2/tree/main/firmware/MonitorHidrico_LOCAL

| Archivo | Contenido |
|---|---|
| `MonitorHidrico_LOCAL.ino` | Firmware: sensores, interrupciones, fusión, EEPROM, Wi-Fi y servidor HTTP |
| `dashboard.html` | Fuente legible del tablero |
| `dashboard_page.h` | El tablero guardado en la flash del Arduino |

## Equipo de trabajo

- Esteban Sequeda
- Santiago Pulido
- Santiago Escobar

Los roles, actividades y contribuciones de cada integrante están en [[17-Anexos]].

## Link del Video demostrativo

https://youtu.be/ieqwXuYQhME

## Actas de reunión

Las actas de las reuniones del equipo (17, 24 y 28 de septiembre de 2026) están en el repositorio, en la carpeta `docs/`:

- 📄 [Actas de reunión del Challenge #2 (PDF)](https://github.com/DrearSanti/IoT-Challenge-2/blob/main/docs/Actas_Reuniones_Challenge2.pdf)

## Nota

Este challenge fue desarrollado para la asignatura Internet de las Cosas (2026-2) de la Facultad de Ingeniería de la Universidad de La Sabana, siguiendo el enunciado del Challenge #2.