# 10 - Estándares de Ingeniería

En este caso se muestran los estándares y normas que se tuvieron en cuenta para diseñar el nodo.

---

## 1. Estándares técnicos aplicados

| Área | Estándar | Aplicación en AERIS |
|---|---|---|
| Arquitectura IoT | ISO/IEC 30141:2024, arquitectura de referencia IoT [18] | Separación en dominios de detección, operación y usuario ([[04-Arquitectura del Sistema]]) |
| Arquitectura IoT | IEEE 2413-2019, marco arquitectónico para IoT [19] | Descripción de la arquitectura por vistas (hardware, software, despliegue) |
| Arquitectura IoT | Modelo de cuatro módulos de Terán et al. [5] | Sensado, embebido, comunicación y analítica en un solo nodo |
| Red inalámbrica | IEEE 802.11 (Wi-Fi) [13] | Radio del UNO R4 en modo estación o punto de acceso, seguridad WPA2 |
| Protocolo web | HTTP/1.1, RFC 9110 [14] | Métodos `GET` y `OPTIONS`, códigos 200/204, `Cache-Control: no-store`, `Connection: close` |
| Resolución de nombres | DNS, RFC 1035 [17] | DNS cautivo del portal `AERIS-XXXX` |
| Hora | NTP v4, RFC 5905 [15] | Marca de tiempo UTC de los registros |
| Bus de sensores | I2C, NXP UM10204 [16] | BME280 (0x76/0x77) y LCD (0x27) en el mismo bus |
| Formato de datos | JSON | Respuestas de `/data` y `/history` |
| Demanda evaporativa | FAO-56 [8] | Ecuación de Tetens para la presión de saturación y el VPD |
| Modelado | UML 2.5.1 (OMG) [20] | Diagramas de casos de uso, clases, estados, secuencias, actividades y despliegue ([[07-Diagramas UML]]) |
| Documentación | Guía de referencias IEEE [24] | Citas numeradas en toda la wiki |

## 2. Buenas prácticas de diseño de ingeniería

- **Requisitos trazables.** Cada requisito del enunciado se relaciona con una decisión de diseño ([[03-Restricciones de Diseño]]) y con una prueba ([[12-Configuración Experimental y Resultados]]).
- **Diseño modular.** El firmware se divide en módulos con responsabilidades separadas ([[06-Diseño de Software]]).
- **Integración incremental.** Cada componente se valida antes de agregar el siguiente.
- **Criterios de aceptación definidos antes de probar.**
- **Declaración explícita de limitaciones.** Lo que no se validó se declara ([[13-Autoevaluación]]).

## 3. Estándares no aplicados que un despliegue real requeriría

| Estándar | Motivo |
|---|---|
| IEC 60529 (grado de protección IP) | La carcasa debería resistir polvo y agua a la intemperie |
| HTTPS / TLS | El tablero y cualquier clave viajan en texto plano dentro de la WLAN |
| Trazabilidad metrológica de los sensores | Para que los datos tuvieran validez oficial |
<!-- ===== FIN PÁGINA ===== -->

---