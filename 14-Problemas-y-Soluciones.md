Esta página documenta los problemas del desarrollo y los detectados en las pruebas y en la revisión del código, con su diagnóstico, la solución adoptada o propuesta y lo aprendido.

---

## 1. Problemas de medición en interrupción

### 1.1 La ISR del TCS230 saturaba el ciclo

**Síntoma:** con la interrupción de D6 conectada todo el tiempo, el resto del programa se volvía lento.

**Diagnóstico:** el TCS230 entrega una frecuencia continua. Con la interrupción siempre activa, el microcontrolador atendía miles de flancos por segundo.

**Solución:** la interrupción de D6 solo se conecta durante la medida (máximo 50 ms) y se desconecta con `detachInterrupt` al terminar.

**Estado:** resuelto.

**Aprendizaje:** una interrupción debe estar activa solo mientras se necesita su evento.

### 1.2 Un `delay` del servidor se comía las pulsaciones

**Síntoma:** mientras el servidor atendía una petición, algunas pulsaciones de los botones se perdían.

**Diagnóstico:** el servidor tenía esperas bloqueantes y los botones se leían en el ciclo principal.

**Solución:** las ISR de los pulsadores encolan el flanco y su marca de tiempo, y la tarea de sensores vacía la cola después. Las respuestas largas (`/history` y la página) se envían en tramos de 480 bytes, uno por vuelta.

**Estado:** resuelto.

**Aprendizaje:** es la misma lección del Challenge #1, ahora con red: en un microcontrolador de un solo hilo, cualquier espera bloqueante le quita tiempo a otra función.

### 1.3 La radio y el I2C no pueden usarse desde una interrupción

**Síntoma:** el enunciado exige medir desde una ISR, pero las librerías de Wi-Fi, I2C, LCD y EEPROM no pueden llamarse desde una interrupción ni desde dos hilos.

**Solución:** separar la **captura** del **procesamiento**. Un `FspTimer` a 1 kHz solo levanta avisos, las ISR de eco y luz solo guardan `micros()`, y todo el trabajo pesado se hace en tareas cooperativas (red cada 2 ms, sensores cada 5 ms).

**Estado:** resuelto.

**Aprendizaje:** en un microcontrolador sin sistema operativo, "medir en otro hilo" se logra con interrupciones cortas y tareas por turnos.

## 2. Problemas de sensado detectados en las pruebas

### 2.1 Error de 5,6 cm en la medición a 100 cm

**Síntoma:** en P2, la lectura a 100 cm fue 94,4 cm (−5,6 cm), mientras que en los demás puntos el error no pasó de 2 cm.

**Diagnóstico:** como el error no crece de forma continua con la distancia, lo más probable es un eco secundario o una superficie mal alineada. El filtro de mediana y el rechazo de saltos de 80 cm no lo corrigen, porque es una desviación sostenida dentro del salto admisible.

**Solución propuesta:** repetir el punto con la superficie perpendicular al sensor y tomar al menos 5 lecturas por punto.

**Estado:** pendiente.

### 2.2 Sobrelectura de temperatura

**Síntoma:** en P4, el BME280 marcó 13,5 °C frente a 12,0 °C de referencia (+1,5 °C).

**Diagnóstico:** la causa probable es el calor que disipan la placa y el módulo cerca del sensor. Afecta al VPD, porque la presión de saturación crece exponencialmente con la temperatura: el nodo sobreestima la demanda evaporativa.

**Solución propuesta:** alejar el BME280 de la placa, repetir la comparación y, si el sesgo se mantiene, aplicar una corrección de desplazamiento en el firmware.

**Estado:** pendiente.

## 3. Problemas de la lógica de fusión

### 3.1 Falsas alarmas sin línea base

**Síntoma:** al encender, cualquier distancia parecía un descenso de nivel.

**Solución:** el score nace en 0 con estado `SIN BASE` hasta que se guarda la referencia desde el menú o con `/savebase`.

**Estado:** resuelto.

### 3.2 El umbral de emergencia es más fino que el error del sensor

**Síntoma:** el atajo de emergencia se dispara con un descenso de 0,8 cm, pero en P2 el error típico del ultrasonido fue de ≈ 2 cm.

**Diagnóstico:** como la fusión compara contra una línea base del mismo punto, un sesgo fijo se cancela; la variación entre lecturas consecutivas, en cambio, puede superar 0,8 cm y producir falsas alarmas. El umbral se escaló al laboratorio (en el Challenge #1 era de 8 cm) para poder demostrar el mecanismo.

**Solución adoptada:** se mantiene para la demostración y se documenta como parámetro de calibración.

**Solución propuesta:** en un tanque real, fijar el umbral por encima de la dispersión medida del sensor y exigir que el descenso se mantenga varias lecturas seguidas.

**Estado:** mitigado.

## 4. Problemas de recursos

### 4.1 Capacidad de la EEPROM

**Síntoma:** los 8 KB de EEPROM del UNO R4 no alcanzan para un histórico largo.

**Solución:** anillo de 160 registros de 40 bytes que sobrescribe el más antiguo, más 4 semanas resumidas y la credencial Wi-Fi al final de la memoria. En total se usan unos 6,6 KB (≈ 81 %).

**Estado:** resuelto dentro del límite; un histórico más largo requiere una tarjeta SD.

## 5. Problemas de seguridad detectados en la revisión del código

### 5.1 Punto de acceso abierto

**Síntoma:** el portal `AERIS-XXXX` se crea con `WiFi.beginAP(apNombre)`, sin contraseña.

**Diagnóstico:** cualquier persona cerca del nodo puede unirse, abrir el tablero y apagar la alarma. Además, si la WLAN se cae unos 2 minutos (8 fallos × 15 s), el nodo abre ese AP de forma automática.

**Solución propuesta:** `WiFi.beginAP(apNombre, clave)` con WPA2 (mínimo 8 caracteres).

**Estado:** pendiente.

### 5.2 El tablero no pide usuario ni clave

**Síntoma:** cualquier equipo dentro de la WLAN puede abrir el tablero y usar sus mandos.

**Diagnóstico:** el requisito de "dispositivos autorizados" queda parcial; la única barrera es la clave de la red.

**Solución propuesta:** autenticación HTTP Basic (RFC 7617) en `despacharHttp`: sin la cabecera `Authorization` correcta, el servidor responde `401` y no entrega ni el tablero ni los mandos.

**Estado:** pendiente.

**Aprendizaje:** restringir un servicio a una red no es lo mismo que restringirlo a dispositivos autorizados; hace falta una segunda barrera.

## 6. Problemas de planificación y documentación

### 6.1 Pruebas de tablero y alarma sin registrar

**Síntoma:** las pruebas que demuestran lo propio del Challenge #2 (P6–P14) no quedaron registradas con datos antes de la entrega.

**Diagnóstico:** se priorizó la validación del sensado y la documentación, y quedó poco tiempo para la corrida completa.

**Solución adoptada:** se declaró la limitación en [[13-Autoevaluación]] y esas pruebas se demostrarán en la sustentación.

**Estado:** pendiente.

**Aprendizaje:** correr el protocolo completo antes de documentar, empezando por las pruebas del requisito central.

### 6.2 Código sin comentarios por función

**Síntoma:** el firmware tiene un encabezado que explica la arquitectura, pero sus 105 funciones no tienen comentarios.

**Solución adoptada:** la documentación técnica de cada módulo está en [[06-Diseño de Software]], [[07-Diagramas UML]] y en `docs/DOCUMENTACION_VERSION_LOCAL.md` del repositorio.

**Estado:** mitigado.

## 7. Síntesis

| Problema | Categoría | Solución | Estado |
|---|---|---|---|
| ISR del TCS230 siempre activa | Interrupciones | Conectar la ISR solo durante la medida | Resuelto |
| Pulsaciones perdidas por el servidor | Concurrencia | Cola de flancos y envío por tramos | Resuelto |
| Wi-Fi e I2C no admiten ISR | Arquitectura | Captura en ISR, proceso en tareas | Resuelto |
| Error de 5,6 cm a 100 cm | Sensado | Repetir con más lecturas | Pendiente |
| Temperatura +1,5 °C | Sensado | Alejar el sensor y corregir | Pendiente |
| Falsas alarmas al arrancar | Fusión | Estado `SIN BASE` | Resuelto |
| Umbral de 0,8 cm < error del sensor | Fusión | Recalibrar con la dispersión medida | Mitigado |
| EEPROM limitada | Recursos | Anillo de 160 registros | Resuelto |
| AP abierto | Seguridad | WPA2 en el AP | Pendiente |
| Tablero sin clave | Seguridad | HTTP Basic | Pendiente |
| Pruebas P6–P14 sin registrar | Planificación | Declarado; se demuestra en la sustentación | Pendiente |
| Código sin comentarios por función | Documentación | Documentado en la wiki | Mitigado |