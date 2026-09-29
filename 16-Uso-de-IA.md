El enunciado exige declarar el uso de herramientas de inteligencia artificial: qué herramienta se usó, el enlace o las instrucciones exactas, cómo se validaron las respuestas y cómo se aplicaron a la solución. Esta página es esa declaración.

---

## 1. Herramientas consultadas

| Herramienta | Quién la usó | Para qué |
|---|---|---|
| Cursor (modelo Grok) | Esteban Sequeda | Ordenar la primera versión de la wiki técnica del nodo a partir del firmware y de la página del tablero |
| Claude (Anthropic) | Santiago Escobar | Reorganizar la wiki del Challenge #2 combinando la wiki técnica del nodo, la wiki del Challenge #1, el enunciado y la rúbrica; proponer el reparto de páginas entre los integrantes; señalar requisitos pendientes |

## 2. Instrucciones enviadas

### 2.1 Cursor (Grok)

La instrucción pedía una subcarpeta dentro de `local/` con una wiki detallada, limitada al nodo local, con el UML completo de la solución.

### 2.2 Claude

1. Revisar el repositorio y la wiki del Challenge #2.
2. Combinar la wiki técnica del nodo (AERIS-local) con la wiki del Challenge #1, usando como contexto el enunciado, la rúbrica y el artículo de Terán et al. [5].
3. Agregar un resumen del Challenge #1 relacionado con el Challenge #2.
4. Generar tres documentos Markdown, uno por integrante, con secciones sin solapamiento, y señalar lo que falte para cumplir el enunciado y la rúbrica.

## 3. Cómo se validaron las respuestas

- **Contraste con el código.** Las interrupciones nombradas (`isrReloj`, `isrEcho`, `isrLuz`, `isrBtn1`, `isrBtn2`), las rutas de `despacharHttp` (`/data`, `/history`, `/measure`, `/savebase`, `/alarmoff`, `/alarmon`), los pesos 0,4 / 0,2 / 0,2 / 0,2, el atajo de 0,8 cm, los umbrales de VPD de 1,2 y 2,5 kPa y los pines D2–D9, D11–D13 se verificaron contra el `.ino` y `dashboard.html`.
- **Contraste con el enunciado.** Cada requisito del enunciado se cruzó con una prueba en [[12-Configuración Experimental y Resultados]].
- **Verificación de referencias.** Los datos bibliográficos y los DOI de las referencias [5], [7] y [25]–[27] se comprobaron en Crossref y en las páginas de los editores.
- **Contraste con hojas de datos.** Las características del UNO R4 WiFi, el BME280 y el TCS230 se revisaron en sus hojas de datos [9]–[12].
- **Sin datos inventados.** Ninguna herramienta generó resultados de medición. Las tablas de resultados se llenaron con la corrida del equipo.
- **Revisión humana.** Cada integrante revisó y editó las páginas a su cargo antes de publicarlas.

## 4. Aplicación a la solución

La IA se usó para **organizar y redactar la documentación** y para identificar brechas frente al enunciado (por ejemplo, la restricción de acceso a dispositivos autorizados y la falta de resultados experimentales). El diseño del circuito, el firmware, las pruebas y las decisiones de diseño son del equipo.

## 5. Declaración de autoría

El equipo declara que revisó, verificó y asume la responsabilidad de todo el contenido de esta wiki y del código entregado.