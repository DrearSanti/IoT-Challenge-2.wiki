# 15 - Conclusiones y Trabajo Futuro

---

## 1. Conclusiones

### 1.1 Cumplimiento del reto

Se logró construir un nodo que mide el nivel del agua y diferentes variables del clima usando un Arduino UNO R4 WiFi. Estas señales se combinan para obtener un índice de riesgo y generar alertas por medio de LEDs, LCD y un tablero web que funciona desde el mismo microcontrolador y la WLAN de la zona. La medición de tiempo crítico ocurre en interrupciones y desde el tablero se puede apagar la alarma física sin perder el dato.

La validación con referencia confirmó la cadena de sensado: el nivel se midió con un error absoluto promedio de 2,16 cm (2,28 %) entre 30 y 200 cm, y la presión y la humedad quedaron dentro de los rangos de referencia. Las pruebas del tablero, la fusión y la alarma no quedaron registradas con datos antes de la entrega; su cumplimiento se sustenta en el diseño y se demostrará en la sustentación ([[13-Autoevaluación]]).

### 1.2 La conectividad como capa, no como dependencia

En el Challenge #1 se propuso agregar comunicación sin hacer que la alerta local dependiera de la red. En este Challenge #2 se pudo comprobar esa idea en donde el tablero agrega consulta remota, histórico y control de la alarma, pero si la WLAN falla, el LCD y el semáforo siguen alertando.

### 1.3 Interrupciones y tareas cooperativas

Como el microcontrolador no tiene un sistema operativo tradicional, la idea de "medir en otro hilo" se maneja separando la **captura** del evento (ISR, durante pocos microsegundos) del **procesamiento**, que se hace por turnos. La radio y el I2C no se pueden ejecutar directamente desde una interrupción, por eso la ISR solamente registra el evento y el trabajo más pesado se hace después, esta separación es la que permite atender el servidor web sin perder mediciones ni pulsaciones. Trabajos recientes con servidores web embebidos en microcontroladores de la familia ESP32 siguen la misma idea: el propio dispositivo sirve la interfaz de monitoreo, sin infraestructura externa [26], [27].

### 1.4 El valor está en la fusión

Igual que en el Challenge #1, el valor del sistema no está en ningún sensor por separado, sino en que sus lecturas coincidan en el tiempo: un descenso de nivel con calor y aire seco es un evento distinto al mismo descenso en clima fresco. Muchos sistemas IoT de monitoreo de reservorios alertan solo con el nivel medido por ultrasonido [25]; AERIS agrega el contexto meteorológico y el VPD para anticipar la pérdida de agua.

### 1.5 Umbrales con distinto grado de respaldo

De los diferentes umbrales usados, solamente los del VPD tienen respaldo directo en la literatura. Los demás son criterio de nuestro equipo y, en este challenge, además se escalaron al laboratorio (1,0 cm y 0,8 cm). Es importante dejar esta limitación clara como parte de los resultados. Además, la validación mostró que el umbral de emergencia de 0,8 cm es más fino que el error típico del ultrasonido (≈ 2 cm) y que la temperatura se sobrelee en +1,5 °C, lo que sobreestima el VPD [8]: un umbral de alarma solo tiene sentido si está por encima del ruido del sensor que lo alimenta.

### 1.6 Restringir a la red no es restringir a dispositivos autorizados

El tablero solo es accesible desde la WLAN de la zona, pero en la versión entregada el punto de acceso de respaldo `AERIS-XXXX` es una red abierta y el tablero no pide usuario ni clave. El requisito de "dispositivos autorizados" queda parcial. La solución (WPA2 en el AP y autenticación HTTP Basic [28] en el tablero) ya está diseñada en [[09-Servidor Web y Tablero de Control]].

### 1.7 Alcance

El sistema identifica condiciones compatibles con un aumento del riesgo de desabastecimiento en un punto de almacenamiento. No declara sequía meteorológica ni reemplaza la red del IDEAM, cuyo diagnóstico nacional de oferta y vulnerabilidad hídrica [7] opera a otra escala.

## 2. Retos del desarrollo

- Migrar de un UNO R3 sin red a un UNO R4 WiFi con servidor web, manteniendo la lógica del Challenge #1.
- Evitar que el servidor HTTP bloqueara la medición y los botones.
- Mantener la ISR del TCS230 activa solo durante la medida.
- Caber en la EEPROM con un histórico útil para el tablero.
- Demostrar en días una lógica de sequía que opera en semanas.
- Correr el protocolo completo de pruebas a tiempo: las pruebas del tablero y la alarma quedaron sin registrar.

El detalle está en [[14-Problemas y Soluciones]].

## 3. Trabajo futuro

### 3.1 Prioridad alta

- **Control de acceso:** WPA2 en el punto de acceso `AERIS-XXXX` y usuario y clave en el tablero.
- **Completar la validación:** registrar las pruebas de tablero, fusión y alarma (P6–P14) y tomar al menos 5 lecturas por punto de distancia.
- **Corregir la temperatura:** alejar el BME280 de la placa y, si el sesgo persiste, aplicar una corrección en el firmware.
- **Reincorporar el buzzer** en paralelo con el LED rojo, como en el Challenge #1.
- **Documentar el código** con un comentario sobre cada función.
- Restringir CORS (hoy `Access-Control-Allow-Origin: *`) al origen del propio tablero.
- **Guardar el cerrojo de la alarma en EEPROM** para que sobreviva a un reinicio.
- **Calibración metrológica** de nivel, temperatura y humedad contra instrumentos de referencia.
- **Recalibrar los umbrales de nivel** (1,0 cm y 0,8 cm) con la geometría de un tanque real y por encima de la dispersión medida del sensor.

### 3.2 Plataforma y escalabilidad

- Vista consolidada de varios nodos en la misma WLAN.
- Almacenamiento en tarjeta SD para un histórico más largo.
- Alimentación con panel solar y batería.
- Carcasa con grado de protección IP (IEC 60529).

### 3.3 Análisis

- Incluir la velocidad de descenso del nivel (derivada) en el índice.
- Umbrales estacionales (temporada seca y de lluvias).
- Validar la lógica con series históricas de la región.

## 4. Balance final

El prototipo cumple con el objetivo de monitorear localmente un punto de almacenamiento: dato actual, histórico corto, alerta en sitio y tablero embebido en la red de la zona. No busca reemplazar la red institucional, sino complementarla directamente en el lugar donde se está midiendo, con un nodo que sigue alertando aunque la red o el tablero no estén disponibles.
