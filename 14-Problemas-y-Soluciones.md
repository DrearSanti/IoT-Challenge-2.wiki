Esta página documenta los problemas reales del desarrollo, su diagnóstico y la solución adoptada.

---

## 1. Problemas de medición en interrupción

### 1.1 La ISR del TCS230 saturaba el ciclo

**Síntoma:** al dejar la interrupción de D6 conectada todo el tiempo, el resto del programa se volvía lento.

**Diagnóstico:** el TCS230 entrega una frecuencia continua. Con la interrupción siempre activa, el microcontrolador atendía miles de flancos por segundo.

**Solución:** la interrupción de D6 solo se conecta durante la medida (máximo 50 ms) y se desconecta con `detachInterrupt` al terminar.

**Aprendizaje:** una interrupción debe estar activa solo cuando su evento se necesita.

### 1.2 Un `delay` del servidor se comía las pulsaciones

**Síntoma:** mientras el servidor atendía una petición, algunas pulsaciones de los botones se perdían.

**Diagnóstico:** el servidor tenía esperas bloqueantes y los botones se leían en el ciclo principal.

**Solución:** las ISR de los pulsadores encolan el flanco y la marca de tiempo; la tarea de sensores vacía la cola después. Además, las respuestas largas (`/history` y la página) se envían en tramos de 480 bytes, una parte por vuelta.

**Aprendizaje:** es la misma lección del Challenge #1, ahora con red: en un microcontrolador de un solo hilo, cualquier espera bloqueante le quita tiempo a otra función.

## 2. Problemas de la lógica de fusión

### 2.1 Falsas alarmas sin línea base

**Síntoma:** al encender, cualquier distancia parecía un descenso de nivel.

**Solución:** el score nace en 0 con estado `SIN BASE` hasta que alguien guarda la referencia desde el menú o con `/savebase`.

### 2.2 Sensibilidad del umbral de 0,8 cm

**Síntoma:** el atajo de emergencia por descenso de nivel es muy sensible.

**Diagnóstico:** 0,8 cm sirve para demostrar el atajo en el laboratorio, pero en un reservorio real puede confundirse con ruido del sensor o con oleaje.

**Solución adoptada:** se dejó para la demostración y se documentó como un parámetro que debe ajustarse con la geometría del tanque real.

## 3. Problemas de recursos

### 3.1 Capacidad de la EEPROM

**Síntoma:** la memoria de datos del UNO R4 no alcanza para un histórico largo.

**Solución:** anillo de 160 registros que sobrescribe el más antiguo, más 4 semanas resumidas para la evaluación de sequía.

## 4. Problemas de red

> ⚠️ PENDIENTE: agregar los problemas reales que hubo con la red. Formato: **Síntoma / Diagnóstico / Solución / Aprendizaje**. Ejemplos de cosas que suelen pasar (**solo si pasaron**):
> - El nodo no se unía a la red de la universidad (redes con portal o WPA2-Enterprise).
> - La IP cambiaba en cada reinicio y había que leerla en el LCD.
> - El navegador del celular no abría la página del portal cautivo.
> - Diferencias al migrar del UNO R3 al UNO R4 (librerías, temporizador, EEPROM).

## 5. Problemas de construcción y logística

> ⚠️ PENDIENTE: agregar los problemas reales de montaje, cableado o logística del Challenge #2, si los hubo.

## 6. Síntesis

| Problema | Categoría | Solución |
|---|---|---|
| ISR del TCS230 siempre activa | Interrupciones | Conectar la ISR solo durante la medida |
| Pulsaciones perdidas por el servidor | Concurrencia | Cola de flancos y envío por tramos |
| Falsas alarmas al arrancar | Fusión | Estado `SIN BASE` hasta guardar la línea base |
| Umbral de 0,8 cm sensible | Fusión | Documentado como parámetro de calibración |
| EEPROM limitada | Recursos | Anillo de 160 registros |