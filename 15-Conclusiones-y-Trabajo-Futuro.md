# 15 - Conclusiones y Trabajo Futuro

---

## 1. Conclusiones

### 1.1 Cumplimiento del reto

Se logró construir un nodo que mide el nivel del agua y diferentes variables del clima usando un Arduino UNO R4 WiFi. Estas señales se combinan para obtener un índice de riesgo y generar alertas por medio de LEDs, LCD y un tablero web que funciona desde el mismo microcontrolador y la WLAN de la zona. En donde la medición de tiempo crítico ocurre en interrupciones y desde el tablero se puede apagar la alarma física sin perder el dato.

### 1.2 La conectividad como capa, no como dependencia

En el Challenge #1 se propuso agregar comunicación sin hacer que la alerta local dependiera de la red. En este Challenge #2 se pudo comprobar esa idea en donde el tablero agrega consulta remota, histórico y control de la alarma, pero si la WLAN falla, el LCD y el semáforo siguen alertando.

### 1.3 Interrupciones y tareas cooperativas

Como el microcontrolador no tiene un sistema operativo tradicional, la idea de "medir en otro hilo" se maneja separando la **captura** del evento (ISR, durante pocos microsegundos) del **procesamiento**, que se hace por turnos. La radio y el I2C no se pueden ejecutar directamente desde una interrupción, por eso la ISR solamente registra el evento y el trabajo más pesado se hace después, lo que hace esta separación es para atender el servidor web sin perder mediciones ni pulsaciones.

### 1.4 Umbrales con distinto grado de respaldo

De los diferentes umbrales usados, solamente los del VPD tienen respaldo directo en la literatura. Los demás son criterio de nuestro equipo y, en este challenge, además se escalaron al laboratorio (1,0 cm y 0,8 cm). Es importante dejar esta limitación clara como parte de los resultados.

## 2. Retos del desarrollo

- Migrar de un UNO R3 sin red a un UNO R4 WiFi con servidor web, manteniendo la lógica del Challenge #1.
- Evitar que el servidor HTTP bloqueara la medición y los botones.
- Mantener la ISR del TCS230 activa solo durante la medida.
- Caber en la EEPROM con un histórico útil para el tablero.
- Demostrar en días una lógica de sequía que opera en semanas.

## 3. Trabajo futuro

### 3.1 Prioridad alta

- Restringir CORS (hoy `Access-Control-Allow-Origin: *`) al origen del propio tablero.
- **Guardar el cerrojo de la alarma en EEPROM** para que sobreviva a un reinicio.
- **Calibración metrológica** de nivel, temperatura y humedad contra instrumentos de referencia.
- **Recalibrar los umbrales de nivel** (1,0 cm y 0,8 cm) con la geometría de un tanque real.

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
<!-- ===== FIN PÁGINA ===== -->

---