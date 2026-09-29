# 11 - Modelo de Negocio

Este modelo toma como base el del Challenge #1 y se actualiza con las nuevas cosas que se agregaron en el Challenge #2
---

## 1. Propuesta de valor

AERIS busca ayudar a las comunidades rurales y autoridades locales de la Sabana Centro y Cundinamarca a **anticiparse al desabastecimiento** en sus propios puntos de almacenamiento, con alerta en sitio y un tablero que cualquier persona abre desde su celular en la red Wi-Fi de la zona, **sin suscripciones, sin nube y sin costo recurrente de plataforma**.

| Dimensión | Red institucional | Challenge #1 | AERIS (Challenge #2) |
|---|---|---|---|
| Escala | Cuenca | Punto de almacenamiento | Punto de almacenamiento |
| Latencia | Consolidación periódica | Inmediata en sitio | Inmediata en sitio y en el tablero (≈ 10 s) |
| Consulta remota | Portal institucional | No | Sí, dentro de la WLAN de la zona |
| Histórico | Oficial y extenso | 4 promedios | 160 registros con hora + 4 semanas |
| Dependencia de infraestructura | Red de comunicaciones | Ninguna | WLAN local (la alerta en sitio no depende de ella) |
| Costo por punto | Alto | Bajo | Bajo |
| Validez oficial | Certificada | Indicativa | Indicativa |

## 2. Segmentos de clientes

| Segmento | Quiénes | Qué necesitan |
|---|---|---|
| Primario | Juntas de acción comunal y acueductos veredales de los municipios en riesgo [2] | Saber cuándo racionar su propio tanque |
| Secundario | Alcaldías y unidades municipales de gestión del riesgo | Ver varios puntos desde la WLAN municipal y activar protocolos con datos locales |
| Terciario | Distritos de riego y usuarios agroindustriales | Anticipar restricciones de suministro |

## 3. Lienzo del modelo de negocio

| Bloque | Contenido |
|---|---|
| Socios clave | Alcaldías (proveen la WLAN), CAR, UAEGRD de Cundinamarca, universidades |
| Actividades clave | Ensamble, instalación, calibración de la línea base, capacitación, mantenimiento |
| Recursos clave | Diseño abierto del nodo, firmware, conocimiento de calibración |
| Propuesta de valor | Alerta temprana local y tablero en la red de la zona, sin costos recurrentes |
| Relación con clientes | Capacitación inicial y soporte de mantenimiento |
| Canales | Alcaldías, convocatorias de gestión del riesgo, juntas de acción comunal |
| Segmentos | Ver sección 2 |
| Estructura de costos | Materiales, ensamble, instalación, capacitación, mantenimiento |
| Fuentes de ingreso | Servicio de instalación y mantenimiento; contratos con alcaldías |

## 4. Estructura de costos

| Categoría | Naturaleza |
|---|---|
| Materiales del nodo | Variable por unidad (ver [[03-Restricciones de Diseño]]) |
| Ensamble y calibración | Variable por unidad |
| Instalación en sitio | Variable por unidad |
| Capacitación a operadores | Semivariable |
| Mantenimiento | Recurrente |
| Desarrollo del firmware y del tablero | Fijo, no recurrente |

## 5. Modelo recomendado

Se mantiene el modelo del Challenge #1: **código abierto con servicio**. El diseño y el firmware se publican con licencia abierta y el ingreso viene de instalar, calibrar, capacitar y mantener. Con el tablero embebido hace que el modelo se fortalezca donde una persona puede desplegar varios nodos en su WLAN sin pagar licencias ni plataforma.

## 6. Ventajas competitivas

- **Costo** muy inferior al de una estación hidrometeorológica.
- **Tablero sin nube:** los datos no salen de la zona y no hay pagos mensuales.
- **Alerta interpretable:** semáforo y porcentaje de riesgo, útiles sin formación técnica.
- **Alarma controlable a distancia:** la autoridad puede apagarla desde su celular sin perder el dato.
- **Fundamento físico** en la demanda evaporativa (VPD).

## 7. Limitaciones y riesgos

- Datos indicativos, sin validez oficial.
- Depende de que la WLAN de la alcaldía cubra el punto de medición (si no, se usa el AP del nodo, con menor alcance).
- Cada nodo es independiente; una vista consolidada de varios nodos requiere desarrollo adicional.
- Requiere capacitación para guardar bien la línea base.
<!-- ===== FIN PÁGINA ===== -->

---