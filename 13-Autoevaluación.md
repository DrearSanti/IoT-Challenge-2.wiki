Esta página evalúa críticamente el protocolo de [[12-Configuración Experimental y Resultados]]: qué demostró, qué quedó sin demostrar y qué debe mejorarse.

---

## 1. Fortalezas del protocolo

### 1.1 Criterios de aceptación definidos antes de probar

Cada requisito del enunciado tiene al menos una prueba con un criterio de aceptación fijado **antes** de ejecutarla. Esto corrige una deficiencia identificada en el Challenge #1, donde los criterios no se habían definido previamente.

### 1.2 Contraste contra referencia en el sensado

Las pruebas de nivel (P2, P3) y de clima (P4) se compararon contra una referencia: cinta métrica para la distancia y valores de referencia para temperatura, humedad y presión. En el Challenge #1 la falta de contraste contra un instrumento de referencia quedó como deficiencia; en este challenge se cerró para las variables principales.

### 1.3 Evidencia observable en varios canales

El firmware permite ver el resultado de casi todas las pruebas por más de una vía: LCD, monitor serial, JSON de `/data` y el tablero. Así se puede contrastar lo que dice el dispositivo con lo que recibe el navegador.

### 1.4 Pruebas de la parte de red

A diferencia del Challenge #1, el protocolo incluye pruebas de aislamiento de red (P10), portal de configuración (P12), concurrencia (P13), autonomía de la alerta sin red (P14) y control de acceso (P15, P16).

### 1.5 Hallazgos útiles para el diseño

Las pruebas ejecutadas no solo confirmaron el funcionamiento: revelaron dos problemas de calibración que afectan directamente las alertas. El umbral de emergencia de 0,8 cm es menor que el error típico del sensor (≈ 2 cm), y la temperatura se sobrelee en +1,5 °C, lo que sesga el VPD. Sin el contraste contra referencia, ninguno de los dos se habría detectado.

## 2. Estado de cada prueba

| Prueba | Estado | Resultado u observación |
|---|---|---|
| P1 Arranque | Parcial | Las variables se muestran en el dispositivo y fueron coherentes con la referencia (4.3); la secuencia de arranque no se documentó con captura |
| P2 Eco | **Ejecutada** | Error absoluto promedio de 2,16 cm (2,28 %) entre 30 y 200 cm. El punto de 100 cm (−5,6 cm) debe repetirse |
| P3 Zona ciega | **Ejecutada** | A 15 cm el nodo reportó −1 (`ajOK: false`), como se diseñó |
| P4 Clima | **Ejecutada** | Presión y humedad dentro de la referencia; temperatura +1,5 °C |
| P5 Luz | No ejecutada | — |
| P6, P7 Fusión y VPD | No registrada | El comportamiento se describe según el diseño |
| P8 Tablero | No registrada | — |
| P9 Apagar alarma | No registrada | — |
| P10 Aislamiento | No registrada | — |
| P11 Histórico | No registrada | — |
| P12 Portal | No registrada | — |
| P13 Concurrencia | No registrada | — |
| P14 Autonomía | No registrada | — |
| P15, P16 Control de acceso | No aplicable a la versión entregada | El firmware no pide clave en el tablero y el AP es abierto (ver 3.4) |

## 3. Deficiencias identificadas

### 3.1 Las pruebas de tablero, fusión y alarma no quedaron registradas

Es la deficiencia más importante. P6–P14 son las pruebas que demuestran la parte nueva del Challenge #2: el tablero embebido, la alarma física y su apagado remoto. No se registraron con datos antes de la entrega, así que su cumplimiento se sustenta en el diseño del firmware y debe demostrarse en la sustentación. La causa fue de planificación: se priorizó la validación del sensado y la documentación, y quedó poco tiempo para la corrida completa.

### 3.2 Pocas repeticiones por punto

En P2 se tomó una lectura por distancia. Con una sola lectura no se puede separar el error sistemático del aleatorio, ni saber si el punto de 100 cm fue un evento aislado. Lo adecuado es tomar al menos 5 lecturas por punto y reportar promedio y desviación estándar.

### 3.3 Referencia de humedad poco precisa

La referencia de humedad fue un rango amplio (50–81 %). Sirve para confirmar el orden de magnitud, pero no para calcular un error. Hace falta un termohigrómetro de referencia puntual.

### 3.4 Control de acceso

En la versión entregada, el punto de acceso `AERIS-XXXX` se abre sin contraseña y el tablero no pide usuario ni clave. Cualquier equipo dentro de la WLAN, o cerca del nodo cuando está en modo portal, puede abrir el tablero y apagar la alarma. P10 demuestra aislamiento respecto a redes externas, pero no autorización por dispositivo: el requisito de "dispositivos autorizados" queda **parcial**.

### 3.5 Umbrales de diseño, no de campo

Los umbrales de 0,8 cm (emergencia), 1,0 cm (normalización del nivel) y los del índice semanal son de diseño, escalados al laboratorio. Los resultados de P2 muestran que el de 0,8 cm es más fino que el error del sensor y puede producir falsas alarmas.

### 3.6 Validación de largo plazo

La semana del índice de sequía dura 7 días de reloj, así que en el tiempo del reto no se puede observar una sequía real de varias semanas. Esa lógica solo puede mostrarse con la simulación del menú, que **no escribe** el histórico de `/history` y no debe presentarse como registro de campo.

### 3.7 Estimulación artificial

Como en el Challenge #1, los cambios de nivel, calor y luz se provocan de forma artificial. Esto valida que la lógica responde, pero no que detecte un evento real de sequía.

### 3.8 Sin comparación de radiación ni caudal

La luz se mide como índice (lux aproximados) sin comparación con un piranómetro, y no hay sensor de caudal; el enunciado admite nivel y/o caudal.

## 4. Evaluación global

El protocolo está bien **diseñado**: cubre todos los requisitos del enunciado con criterios de aceptación definidos de antemano. Su **ejecución** quedó incompleta. Se validó con referencia la cadena de sensado (nivel, temperatura, humedad y presión), y esa validación produjo hallazgos concretos sobre la calibración del umbral de nivel y el sesgo de temperatura. En cambio, las pruebas que demuestran lo propio del Challenge #2 (tablero embebido, alarma física, apagado remoto y control de acceso) no quedaron registradas.

| Aspecto | Valoración |
|---|---|
| Diseño del protocolo | Completo: cada requisito tiene prueba y criterio |
| Sensado | Validado con referencia |
| Tablero, fusión y alarma | No registrado; se demostrará en la sustentación |
| Control de acceso | Parcial: solo aislamiento de red |
| Repetibilidad | Insuficiente: una lectura por punto |

## 5. Qué se haría distinto

1. **Correr el protocolo completo antes de documentar**, empezando por las pruebas del requisito central (P8, P9, P10), no por las de sensado.
2. **Tomar al menos 5 lecturas por punto** en P2 y reportar promedio y desviación estándar.
3. **Usar referencias puntuales** (termohigrómetro) en lugar de rangos.
4. **Registrar evidencia en el momento**: capturas del tablero, foto del LCD y del LED, y JSON de `/data` y `/history`.
5. **Implementar y probar el control de acceso** (clave del AP y del tablero) antes de la validación, no después.
6. **Recalibrar el umbral de emergencia** con la dispersión medida del sensor, antes de usarlo como criterio de alarma.