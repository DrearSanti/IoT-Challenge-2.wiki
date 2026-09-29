Esta página evalúa críticamente el protocolo de [[12-Configuración Experimental y Resultados]]: qué demuestra, qué no demuestra y qué debería mejorarse.

---

## 1. Fortalezas del protocolo

### 1.1 Cobertura de los requisitos del enunciado

Cada requisito del enunciado tiene al menos una prueba asociada con un criterio de aceptación definido **antes** de ejecutarla. Esto corrige una deficiencia identificada en el Challenge #1, donde los criterios de aceptación no se habían fijado previamente.

### 1.2 Integración incremental

Se repitió la estrategia del Challenge #1: validar cada componente antes de agregar el siguiente. Esto acota el diagnóstico cuando algo deja de funcionar.

### 1.3 Evidencia observable en varios canales

El firmware permite ver el resultado de casi todas las pruebas por más de una vía: LCD, monitor serial, JSON de `/data` y el tablero. Eso permite contrastar lo que dice el dispositivo con lo que recibe el navegador.

### 1.4 Pruebas de la parte de red

A diferencia del Challenge #1, el protocolo incluye pruebas de aislamiento de red (P10), portal de configuración (P12), concurrencia (P13) y autonomía de la alerta sin red (P14).

## 2. Deficiencias identificadas

| Prueba | ¿El resultado es observable? | Hueco |
|---|---|---|
| P1–P3, P5, P8, P11–P13 | Sí: LCD, Serial, JSON y página | ⚠️ Confirmar que quedaron llenas las tablas de la página 12 |
| P4 | Sí, si hay un termohigrómetro aparte | El nodo no corrige el error; solo se anota |
| P6 y P7 | Sí, con línea base y VPD | Los umbrales de 0,8 cm y 1,2 kPa son de diseño, no de un tanque medido en campo |
| P9 | Sí, con el botón del tablero y D9 | El apagado no se guarda en EEPROM: al reiniciar, la alarma vuelve a quedar habilitada |
| P10 | Sí, por ausencia de ruta pública | Demuestra aislamiento de red, pero no autorización por dispositivo |
| Repetibilidad del eco | El Serial da una línea por segundo | ⚠️ Indicar si se hicieron N repeticiones por punto |
| Radiación | Hay lux aproximados | No hay comparación con un piranómetro |
| Caudal | No aplica | No hay sensor de caudal; el enunciado admite nivel y/o caudal |

### 2.1 Validación de largo plazo

La semana del índice de sequía dura 7 días de reloj. En el tiempo del reto no se puede observar una sequía real de varias semanas. En la sustentación esa parte se muestra con el historial del menú o con la simulación, y hay que decirlo así. Las simulaciones manual y automática **no escriben** el histórico de `/history` y no deben presentarse como registros de campo.

### 2.2 Estimulación artificial

Como en el Challenge #1, los cambios de nivel, calor y luz se provocaron de forma artificial (mover el blanco, acercar calor, tapar el sensor). Esto valida que la lógica responde, pero no que detecte un evento real de sequía.

### 2.3 Seguridad del tablero

P15 y P16 comprueban que sin clave no se entra al tablero ni al punto de acceso. El protocolo no prueba ataques más elaborados: la clave del tablero viaja sin cifrar (no hay HTTPS) y cualquiera que la conozca puede apagar la alarma.

> ⚠️ PENDIENTE: si Esteban **no** aplica el arreglo, reemplazar el párrafo anterior por: "En el código entregado el punto de acceso `AERIS-XXXX` es una red abierta y el tablero no pide clave: cualquier equipo cerca del nodo o dentro de la WLAN puede abrirlo y apagar la alarma. El requisito de dispositivos autorizados queda parcial".

## 3. Evaluación global

El protocolo cubre el camino que el reto pide demostrar: medición por interrupción, alerta en el dispositivo, tablero en el propio Arduino, histórico y apagado de la alarma física. No cubre una calibración metrológica ni un ensayo de varias semanas en campo.

> ⚠️ PENDIENTE: cuando estén los resultados, escribir 3 o 4 líneas con la valoración del equipo: qué pruebas salieron bien a la primera, cuáles hubo que repetir y qué se haría distinto.