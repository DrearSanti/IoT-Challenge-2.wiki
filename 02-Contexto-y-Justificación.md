## 1. Contexto del problema
### 1.1 Situación hidrológica de la región

Durante el 2026, el Gobierno Nacional y el IDEAM confirmaron que el Fenómeno de El Niño empezó antes de lo esperado [1]. Esto aumentó los problemas ambientales, climáticos e hidrológicos que ya existen desde hace tienpo en la Sabana de Bogotá y gran parte de Cundinamarca. La disponibilidad de agua dulce en la región se convierte en un problema hídrico, las actividades agroindustriales y la salud pública, principalmente por dos situaciones que están pasando al mismo tiempo, como lo es la disminución de las lluvias en las abastecedoras y el aumento de la evaporación por radiación solar [1].

### 1.2 Municipios en riesgo

La Corporación Autónoma Regional de Cundinamarca (CAR) identificó 35 municipios con riesgo extremo de desabastecimiento de agua e incendios forestales, principalmente por el agotamiento de las fuentes superficiales y de los reservorios locales, entre estos municipios están Soacha, Ricaurte, Nilo, Tocaima, Guachetá, San Juan de Rioseco y Ráquira, identificados por las autoridades ambientales[2].

### 1.3 Presión sobre los caudales

El alto consumo de agua para actividades industriales y para los distritos de riego también afecta los caudales de los ríos en todo Cundinamarca. También, las autoridades distritales tipificaron 16 escenarios de riesgo crítico para la región metropolitana; entre ellos, el desabastecimiento de agua potable y la caída de los niveles de los embalses en donde nos deja en claro la gran vulnerabilidad hídrica actual que enfrentan los grandes centros urbanos[3].

### 1.4 El vacío que atiende el proyecto

Por esta situación se plantearon planes de contingencia para mejorar el monitoreo hidrometeorológico continuo [4]. Aun así, hacen falta herramientas locales y comunitarias que puedan analizar al mismo tiempo las variables del clima y el nivel del agua. Por lo que se plantea una infraestructura de vigilancia distribuida basada en IoT, complementaria a las redes institucionales, con un **tablero de control** en una WLAN que las autoridades locales ya proveen en la zona.

## 2. Planteamiento del reto

> Desarrollar un prototipo funcional de un sistema IoT de bajo costo para monitorear la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento en la región Sabana Centro (Cundinamarca), y alertar rápidamente a la comunidad y a las autoridades locales ante niveles de desabastecimiento o sequía peligrosos.

### 2.1 Pregunta guía

¿Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y/o caudal del agua, la evaporación potencial y variables meteorológicas (radiación solar, temperatura, humedad y presión atmosférica) en la región Sabana Centro, que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas y emita alertas tempranas y en un tablero de control local a las autoridades de manera efectiva?

## 3. Justificación

### 3.1 Complementariedad con las redes institucionales

La red del IDEAM trabaja a escala de cuenca y reúne la información de manera periódica. Por ejemplo, un reservorio de una vereda puede quedarse sin agua aunque los indicadores generales de la cuenca todavía estén en niveles normales. El nodo AERIS se enfoca en específicamente un punto específico de almacenamiento y puede reaccionar en cuestión de segundos. La idea no es reemplazar la red oficial que exista, sino cubrir una escala más pequeña que esta no alcanza, pero tiene una importancia significativa.

### 3.2 Detección de eventos complejos mediante fusión

Una bajada del nivel acompañada de calor, aire seco y mucha radiación puede representar más riesgo que una bajada cuando el clima está fresco y húmedo, porque las condiciones pueden hacer que el agua se pierda más rápido. Por esto mismo un solo sensor no sirve para diferenciar bien estos dos casos, pero al combinar varias señales sí se puede tener una mejor idea del riesgo. Siendo esta la conclusión central del Challenge #1 y se mantiene en este challenge #2

### 3.3 Tablero en la red de la zona, no en la nube

Las autoridades pueden ver el tablero desde un navegador conectado a la WLAN y el acceso esta limitado a la red. Por eso el mismo microcontrolador funciona como servidor web. Así no depende de internet ni de un servicio externo, no hay que pagar una plataforma mensualmente y los datos se mantienen dentro de la zona, recalcando la importancia de no depender del internet en caso de algún desabastecimiento de energia.

### 3.4 La alerta local no depende de la red

En la Sabana Centro y gran parte de Cundinamarca la conexión a internet y a redes no es igual que en ciudades principales. Por eso la alerta local, usando el LCD, el semáforo y la alarma roja, sigue funcionando aunque la WLAN falle. La red es una capa adicional, como se propuso en el trabajo futuro del Challenge #1.

### 3.5 Anticipación

Para tomar una decisión de racionamiento a tiempo no basta con saber que el nivel bajó, lo mas importante es saber si las condiciones actuales hacen probable que siga bajando. El VPD y el índice de sequía por periodo nos brindad esa anticipación.

## 4. Alcance del proyecto

**Incluye:** un nodo que mide nivel de agua, temperatura, humedad, presión y un índice de luz; calcula VPD y un índice de riesgo; alerta en sitio; sirve un tablero en la WLAN con valor actual, histórico reciente, notificaciones y apagado de la alarma.

**No incluye:** medición de caudal (el enunciado admite nivel y/o caudal), certificación metrológica, validez oficial de los datos, despliegue en campo ni red de varios nodos con base de datos común.

El sistema **identifica condiciones compatibles con un aumento del riesgo de sequía**. No declara sequía meteorológica.