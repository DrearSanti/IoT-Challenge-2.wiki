# 07 - Diagramas UML

Diagramas del sistema según UML 2.5.1 [20], dibujados con Mermaid. El sketch es procedural, así que las "clases" representan los módulos lógicos del `.ino`: agrupan su estado y sus funciones reales. Las únicas clases de C++ son las de las librerías (`WiFiServer`, `FspTimer`, `Adafruit_BME280`, `LiquidCrystal_I2C`).

---

## 1. Casos de uso

Actores: la **autoridad** (navegador en la WLAN o en el AP), el **operador** junto al nodo (LCD y pulsadores) y el **temporizador**, que dispara el ciclo sin intervención humana.

```mermaid
flowchart LR
  Aut(("Autoridad"))
  Op(("Operador"))
  Tm(("Temporizador"))
  subgraph nodo [Nodo AERIS]
    UC1["Ver valor actual e historico"]
    UC2["Tomar medicion y guardarla"]
    UC3["Guardar linea base"]
    UC4["Cambiar intervalo de guardado"]
    UC5["Apagar o activar alarma roja"]
    UC6["Encender o apagar la matriz"]
    UC7["Unir el nodo a una WLAN"]
    UC8["Abrir el portal si no hay red"]
    UC9["Leer variables en el LCD"]
    UC10["Simular sequia en el menu"]
    UC11["Medir en segundo plano"]
    UC12["Evaluar riesgo y LEDs"]
  end
  Aut --> UC1
  Aut --> UC2
  Aut --> UC3
  Aut --> UC4
  Aut --> UC5
  Aut --> UC6
  Aut --> UC7
  Aut --> UC8
  Op --> UC7
  Op --> UC8
  Op --> UC9
  Op --> UC10
  Op --> UC3
  Tm --> UC11
  Tm --> UC12
  UC11 --> UC12
  UC2 --> UC12
```

| Caso | Incluye | Notas |
|---|---|---|
| Ver valor actual | — | `GET /data`. No dispara una medición nueva |
| Ver histórico | — | `GET /history`, hasta 160 filas |
| Tomar medición | Evaluar riesgo | `GET /measure`. Mide, guarda una fila manual y refresca los LEDs |
| Guardar línea base | Tomar medición | `GET /savebase` o menú «Guardar base» |
| Apagar alarma | — | `GET /alarmoff`. El score no cambia |
| Unir a la WLAN | — | Formulario `/wifi` o `/save` en el portal |
| Medir en segundo plano | Evaluar riesgo | Distancia cada 350 ms y clima cada 2 s |

## 2. Paquetes

```mermaid
flowchart TB
  subgraph fw [Firmware MonitorHidrico_LOCAL]
    P1["Reloj e ISR"]
    P2["Distancia"]
    P3["Ambiente"]
    P4["Fusion"]
    P5["Interfaz fisica"]
    P6["Memoria"]
    P7["Enlace"]
    P8["Servidor HTTP"]
  end
  subgraph ui [Presentacion]
    P9["Tablero en flash"]
    P10["Visor PC local"]
  end
  P1 --> P2
  P1 --> P3
  P1 --> P5
  P1 --> P8
  P2 --> P4
  P3 --> P4
  P4 --> P5
  P4 --> P6
  P7 --> P8
  P8 --> P9
  P6 --> P8
  P9 --> P10
```

## 3. Componentes

```mermaid
flowchart LR
  subgraph mcu [RA4M1]
    REL["RelojTareas"]
    DIS["Distancia"]
    AMB["Ambiente"]
    FUS["Fusion"]
    MENU["MenuLcd"]
    MEM["EepromAnillo"]
    WIFI["EnlaceWifi"]
    HTTP["HttpCooperativo"]
  end
  FLASH["dashboard_page.h"]
  BROWSER["Navegador"]
  REL --> DIS
  REL --> AMB
  REL --> WIFI
  REL --> HTTP
  DIS --> FUS
  AMB --> FUS
  FUS --> MENU
  FUS --> MEM
  WIFI --> HTTP
  HTTP --> FLASH
  FLASH --> BROWSER
  BROWSER --> HTTP
```

## 4. Despliegue

```mermaid
flowchart TB
  subgraph sitio [Punto de medicion]
    UNO["Arduino UNO R4 WiFi\npuerto 80\nEEPROM\nflash con la pagina"]
  end
  subgraph wlan [WLAN de la zona o AP AERIS-XXXX]
    TEL["Telefono o PC\nnavegador"]
    PC["PC con el visor de local/\npuerto 5174 opcional"]
  end
  NTP["Servidor NTP\nsolo si hay salida"]
  UNO --- wlan
  TEL -->|"GET / y /data"| UNO
  PC -->|"GET /data y /history"| UNO
  UNO -.->|"UDP 123 si hay internet"| NTP
```

El visor del PC no guarda lecturas. Si está apagado, el tablero servido por el Arduino sigue completo.

## 5. Clases lógicas

```mermaid
classDiagram
  class RelojTareas {
    +uint32 tickMs
    +uint8 pedirRed
    +uint8 pedirSensor
    +bool timerOk
    +isrReloj()
    +iniciarRelojTareas() bool
    +relojMs() uint32
  }
  class Distancia {
    +DistFase distFase
    +float distancia
    +bool ajOK
    +isrEcho()
    +dispararTrig()
    +avanzarDistancia()
    +publicarDistanciaLista()
  }
  class Ambiente {
    +float temperatura
    +float humedad
    +float presion
    +long luz
    +bool bmeOK
    +bool tcsOK
    +isrLuz()
    +pedirLuz()
    +avanzarLuz()
    +aproximarLux() float
  }
  class Fusion {
    +float scoreRiesgo
    +int8 estadoRiesgo
    +bool alarmaRojaActiva
    +bool hayBaseGuardada
    +calcularVPD() float
    +calcularProbabilidadEvaporacion() float
    +evaluarRiesgo()
    +actualizarLeds()
    +fijarAlarmaRoja(bool)
  }
  class MenuLcd {
    +Nivel nivel
    +accionPulsador1Corto()
    +accionPulsador1Largo()
    +mostrarRotacion()
    +gestionarSimManual()
  }
  class Memoria {
    +Semana historial[4]
    +MetaHistoricoWeb metaWeb
    +RegistroWeb anillo[160]
    +guardarRegistroWeb(bool) bool
    +cerrarSemana()
    +inicializarHistoricoWeb()
  }
  class EnlaceWifi {
    +bool modoPortal
    +bool horaSincronizada
    +iniciarWiFi()
    +gestionarWiFi()
    +iniciarPortalAP()
    +arrancarNtp()
  }
  class ServidorHttp {
    +uint8 fase[2]
    +atenderServidorWeb()
    +despacharHttp()
    +pasoHistorico()
    +pasoPagina()
    +pasoMide()
    +imprimirJsonTelemetria()
  }
  class Tablero {
    +load()
    +alarma(bool)
    +tool(ruta)
  }
  RelojTareas --> Distancia : pedirSensor
  RelojTareas --> Ambiente : pedirSensor
  RelojTareas --> ServidorHttp : pedirRed
  RelojTareas --> EnlaceWifi : pedirRed
  Distancia --> Fusion
  Ambiente --> Fusion
  Fusion --> MenuLcd
  Fusion --> Memoria
  EnlaceWifi --> ServidorHttp
  ServidorHttp --> Memoria
  ServidorHttp --> Fusion : alarmoff / measure
  Tablero --> ServidorHttp
```

## 6. Datos persistentes

```mermaid
classDiagram
  class WifiCreds {
    +uint32 magic
    +uint8 version
    +char ssid[33]
    +char pass[65]
    +uint8 crc
  }
  class Semana {
    +float nivel
    +float temperatura
    +float humedad
    +float presionMin
    +float presionMax
    +long luz
    +uint8 valida
  }
  class RegistroWeb {
    +uint32 epochUTC
    +float temperatura
    +float humedad
    +float presion
    +float distancia
    +int32 luz
    +float vpd
    +float evaporacion
    +float score
    +uint8 flags
  }
  class MetaHistoricoWeb {
    +uint32 magic
    +uint16 version
    +uint16 siguiente
    +uint16 cantidad
    +uint16 intervaloAutoMin
  }
  MetaHistoricoWeb "1" --> "*" RegistroWeb : anillo de 160
  class IndiceSemanas {
    +uint8 indiceSemanaActual
  }
  IndiceSemanas --> "4" Semana
```

## 7. Diagramas de estados

### 7.1 Enlace Wi-Fi

```mermaid
stateDiagram-v2
  [*] --> LeyendoEeprom
  LeyendoEeprom --> Portal: sin credencial valida
  LeyendoEeprom --> IntentandoSta: hay SSID
  IntentandoSta --> EnRed: hay IP
  IntentandoSta --> Portal: no entra
  EnRed --> EnRed: reintento si se cae
  EnRed --> Portal: 8 fallos seguidos
  Portal --> IntentandoSta: /save con SSID
  EnRed --> Portal: menu Config WiFi o BTN1+BTN2 4 s o /wifi/portal
```

### 7.2 Menú del LCD

```mermaid
stateDiagram-v2
  [*] --> Rotacion
  Rotacion --> Menu: pulsador 1 largo
  Menu --> Rotacion: opcion 8 o pulsador 2
  Menu --> Variables: opcion 1
  Menu --> Confirmacion: opcion 2 Guardar base
  Menu --> Historial: opcion 3
  Menu --> SimManual: opcion 4
  Menu --> SimAuto: opcion 5
  Menu --> Evaporacion: opcion 6
  Menu --> Portal: opcion 7 borra Wi-Fi
  Variables --> VariableUnica: pulsador 1 largo
  VariableUnica --> Variables: pulsador 2
  Confirmacion --> Menu: 1200 ms
  Historial --> Menu: pulsador 2
  Evaporacion --> Menu: pulsador 2
  SimAuto --> Menu: pulsador 2
  SimManual --> Menu: fin o pulsador 2
```

Pulsador 1 corto avanza, largo (600 ms) entra y pulsador 2 vuelve. En rotación el LCD cambia cada 3 s: temperatura y humedad, presión, distancia y luz.

### 7.3 Distancia

```mermaid
stateDiagram-v2
  [*] --> Reposo
  Reposo --> Eco: cada 350 ms, sensor libre
  Eco --> Pausa: muestra valida o timeout
  Eco --> Lista: ya van 3 muestras
  Pausa --> Eco: pasaron 70 ms
  Lista --> Reposo: publicarDistanciaLista
```

### 7.4 Luz

```mermaid
stateDiagram-v2
  [*] --> Quieta
  Quieta --> Midiendo: pedirLuz cada 2 s
  Midiendo --> Lista: ISR vio el pulso en bajo
  Midiendo --> Lista: pasaron 50 ms sin pulso
  Lista --> Quieta: tarea copia lux y suelta D6
```

### 7.5 Cliente HTTP (uno por cada una de las dos ranuras)

```mermaid
stateDiagram-v2
  [*] --> Libre
  Libre --> Lee: server.available
  Lee --> Libre: cabecera de mas de 1500 ms
  Lee --> Libre: /data /alarmoff /alarmon /heart /matrixoff /setinterval
  Lee --> Historico: /history
  Lee --> Mide: /measure o /savebase
  Lee --> Pagina: cualquier otro GET
  Historico --> Libre: JSON completo
  Mide --> Libre: sensores listos o 800 ms
  Pagina --> Libre: flash enviada en trozos de 480 bytes
```

### 7.6 Alarma del LED rojo

```mermaid
stateDiagram-v2
  [*] --> Habilitada
  Habilitada --> Apagada: GET /alarmoff
  Apagada --> Habilitada: GET /alarmon
  Habilitada --> Habilitada: riesgo alto o VPD muy alto enciende D9
  Apagada --> Apagada: D9 permanece en bajo
```

### 7.7 Simulación manual

```mermaid
stateDiagram-v2
  [*] --> Espera
  Espera --> Midiendo: pulsador 1 y sensores libres
  Midiendo --> Pausa: distancia y luz listas
  Pausa --> Espera: 600 ms y faltan muestras
  Pausa --> Resultado: ya hay 4 muestras
  Resultado --> [*]: 4 s y vuelve el menu
```

La simulación no escribe el histórico de `/history`.

## 8. Diagramas de secuencia

### 8.1 Arranque

```mermaid
sequenceDiagram
  participant S as setup
  participant R as Reloj
  participant D as Distancia
  participant L as Luz
  participant W as Enlace
  S->>R: iniciarRelojTareas
  S->>D: primera rafaga, tope 800 ms
  S->>L: un pulso, tope 80 ms
  S->>S: prueba de LEDs
  S->>W: si BTN1 y BTN2 estan bajos, borra credencial
  S->>W: iniciarWiFi
  alt hay SSID en EEPROM
    W->>W: conectar estacion
  else no hay SSID
    W->>W: portal AERIS-XXXX
  end
```

### 8.2 Una vuelta del ciclo

```mermaid
sequenceDiagram
  participant I as isrReloj
  participant L as loop
  participant N as Tarea de red
  participant S as Tarea de sensores
  I->>I: tickMs++
  I->>L: pedirRed cada 2 ms
  I->>L: pedirSensor cada 5 ms
  L->>N: gestionarWiFi y atenderServidorWeb
  L->>S: tareaSensores
  Note over I,S: La ISR no llama a Wi-Fi ni a I2C
```

### 8.3 Eco del ultrasonido

```mermaid
sequenceDiagram
  participant T as tareaSensores
  participant P as pin TRIG D2
  participant I as isrEcho D3
  participant F as filtro
  T->>P: pulso de 20 us
  P-->>I: flanco de subida
  I->>I: ecoRiseUs = micros
  P-->>I: flanco de bajada
  I->>I: ecoDuracionIsr y ecoCapturado
  T->>I: copia la duracion con interrupciones cerradas
  T->>F: cm = duracion * 0.0343 / 2
  F->>F: mediana de 3 y suavizado alfa 0.30
```

### 8.4 El tablero pide el valor actual

```mermaid
sequenceDiagram
  participant B as Navegador
  participant H as Servidor HTTP
  participant M as Memoria de trabajo
  B->>H: GET /data
  H->>M: imprimirJsonTelemetria
  M-->>H: JSON con sensores, VPD, score, alarmaRoja
  H-->>B: 200 application/json
  Note over B,H: No se dispara una medicion nueva
```

### 8.5 Medición pedida desde el tablero

```mermaid
sequenceDiagram
  participant B as Navegador
  participant H as pasoMide
  participant D as Distancia
  participant A as Ambiente
  participant F as Fusion
  participant E as EEPROM
  B->>H: GET /measure
  H->>A: leer BME280
  H->>D: iniciar rafaga
  H->>A: pedirLuz
  loop cada vuelta de la tarea de red
    H->>D: avanzarDistancia
    H->>A: avanzarLuz
  end
  H->>F: evaluarRiesgo y actualizarLeds
  H->>E: guardarRegistroWeb manual
  H-->>B: ok, timeOK, count
```

`/savebase` sigue la misma secuencia y además copia las lecturas como línea base.

### 8.6 Apagar la alarma física

```mermaid
sequenceDiagram
  participant B as Navegador
  participant H as despacharHttp
  participant F as Fusion
  participant D9 as LED rojo D9
  B->>H: GET /alarmoff
  H->>F: fijarAlarmaRoja false
  F->>D9: LOW inmediato
  H-->>B: ALARMA APAGADA
  Note over F,D9: Las vueltas siguientes no vuelven a encender D9
  B->>H: GET /alarmon
  H->>F: fijarAlarmaRoja true
  F->>D9: actualizarLeds si el riesgo o el VPD lo piden
  H-->>B: ALARMA ACTIVADA
```

### 8.7 Portal y credencial Wi-Fi

```mermaid
sequenceDiagram
  participant Tel as Telefono en AERIS-XXXX
  participant DNS as DNS cautivo
  participant H as HTTP
  participant E as EEPROM
  Tel->>DNS: cualquier nombre
  DNS-->>Tel: IP del UNO
  Tel->>H: GET /save?s=SSID&p=clave
  H-->>Tel: Guardado. Conectando
  H->>E: guardar credencial con CRC
  H->>H: intentar estacion 20 s
  alt hay IP
    H->>H: servidor en la WLAN
  else falla
    H->>H: vuelve a abrir el AP
  end
```

## 9. Diagramas de actividades

### 9.1 Tarea de sensores

```mermaid
flowchart TD
  A["Inicio de tareaSensores"] --> B["Vaciar cola de botones"]
  B --> C{"Distancia en reposo y pasaron 350 ms"}
  C -->|si| D["Iniciar rafaga"]
  C -->|no| E["Si hay rafaga, avanzar un paso"]
  D --> E
  E --> F{"Clima libre y pasaron 2 s"}
  F -->|si| G["Leer BME280 y pedir un pulso de luz"]
  F -->|no| H["Si la luz esta midiendo, avanzar un paso"]
  G --> H
  H --> I{"Cierra la semana de 7 dias"}
  I --> J["evaluarRiesgo"]
  J --> K["actualizarLeds"]
  K --> L["Guardar anillo si vencio el intervalo"]
  L --> M{"Pantalla segun el menu"}
  M --> N["Rotacion, variable, evaporacion, sim o confirmacion"]
  N --> Z["Regresa al loop"]
```

### 9.2 Cierre de una muestra de distancia

```mermaid
flowchart TD
  A["cm calculado"] --> B{"20 cm a 400 cm"}
  B -->|si| C["Entra al arreglo de validas"]
  B -->|no| D["No entra"]
  C --> E{"Ya hay 3 intentos"}
  D --> E
  E -->|no| F["Pausa 70 ms"]
  E -->|si| G["Mediana"]
  G --> H{"Salto mayor a 80 cm"}
  H -->|si, primera vez| I["Se rechaza y se conserva el suavizado"]
  H -->|si, segunda vez| J["Se acepta el salto"]
  H -->|no| K["Suavizado: 0.30 mediana + 0.70 anterior"]
```

Los diagramas de actividad de la fusión, los LEDs y la evaporación están en [[08-Lógica de Fusión y Alertas]].

## 10. Dependencias que no se cruzan

La ISR de reloj no llama a Wi-Fi ni a I2C. La ISR de eco solo guarda `micros()`. La ISR de luz hace lo mismo y se desconecta al terminar el pulso, porque el TCS230 oscila de forma continua. Los botones encolan el flanco y el menú se resuelve en la tarea de sensores.