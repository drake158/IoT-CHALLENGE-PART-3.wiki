# Motivación
La motivación del proyecto es contar con una alerta temprana de deslizamientos que funcione aun sin internet. En muchas zonas rurales la conexión falla y depender de la nube agrega retrasos y riesgos. Con un ESP32 y un servidor embebido el procesamiento ocurre en el lugar. Las alertas son rápidas y visibles. El dashboard está disponible dentro de la red local de la Alcaldía para quienes lo necesitan.

También buscamos una solución de bajo costo y fácil de instalar. Así puede adoptarse en comunidades con pocos recursos. El proyecto además fortalece el aprendizaje en sensores, programación con interrupciones, fusión de datos y creación de interfaces simples. La base es escalable para añadir mejores sensores, mejores filtros y un enlace externo con la nube, sin perder la autonomía local.

---

# Resumen
En la etapa final del challenge, retomaremos el dispositivo IoT diseñado en fases previas y lo conectaremos a la nube mediante una Raspberry Pi que actuará como gateway. La telemetría de los sensores se enviará a través de MQTT, mediante el broker Mosquitto, siguiendo el modelo publicador/suscriptor. Se conservarán todas las funcionalidades desarrolladas previamente y se añadirá la integración con el dashboard en línea de Ubidots para la visualización de datos.

---

# Justificación
La integración de un servidor embebido en el dispositivo se justifica por su capacidad de procesar datos localmente, reducir la dependencia de la conectividad externa y garantizar la continuidad del servicio en entornos críticos.

En primer lugar, el uso de un servidor embebido permite que los datos de los sensores escogidos durante la primera fase (acelerómetro, lluvia, humedad del suelo, vibración) se analicen directamente en el dispositivo, generando alertas inmediatas sin necesidad de depender de la nube. Este enfoque de “edge computing” reduce la latencia y hace que los sistemas de alerta sean más confiables, especialmente en zonas rurales con conectividad inestable [2].

Otra ventaja clave es la resiliencia ante fallos de red. Como evidencia el estudio "Landslide Monitoring and Early Warning System based on Edge Computing" la operación local del sistema con servidores intermedios permite mantener el registro de datos y la activación de alertas, incluso cuando la red móvil presenta interrupciones temporales [2].

Finalmente, estudios recientes resaltan que los sistemas IoT aplicados a deslizamientos no solo deben ser tecnológicamente eficientes, sino también autónomos y de bajo costo, para poder implementarse en comunidades vulnerables donde la infraestructura es limitada. El procesamiento local mediante servidores embebidos es, por tanto, una solución práctica que fortalece la efectividad de los sistemas de alerta temprana y aporta directamente a la reducción de riesgos de desastre [3].

---

# Solución Propuesta

## Críterios de diseño y estándares

### Estándares de ingeniería aplicados
Para el desarrollo del prototipo IoT de detección de deslizamientos se tuvieron en cuenta los siguientes estandares básicos de ingeniería:

- Seguridad electrica: se emplean dispositivos de bajo voltaje (3.3V y 5V), lo cual evita riesgos electricos para usuarios y operadores.  
- Proteccion ambiental: los sensores y componentes estarán protegidos en una caja plástica con nivel de sellado básico, lo que reduce afectaciones por lluvia y polvo.  
- Confiabilidad: se implementa la lectura de al menos tres variables diferentes (inclinación, lluvia y humedad/vibración), de modo que la alerta no dependa de una única variabale.  
- Compatibilidad de red: el sistema utiliza un servidor web embebido en el ESP32 que solo funciona dentro de la red de la Alcaldía, cumpliendo con la restricción planteada.  
- Usabilidad: el tablero de control es accesible desde cualquier navegador en un PC o celular conectado a la WLAN, sin necesidad de instalar software adicional.  
- Conectividad: el tablero de control será accesible a través de la plataforma Ubidots desde cualquier dispositivo conectado a cualquier red de internet.

### Criterios de diseño establecidos
Los criterios de diseño definidos para el prototipo fueron los siguientes:

1. Numero de variables mínimas: el sistema debe integrar al menos tres señales independientes (inclinación, lluvia, humedad/vibración) para validar una alerta.

2. Lógica de fusión: la activación de las alarmas debe depender de las multiples variables medidas.

3. Notificaciones "in situ": se implentarán notificaciones en el lugar de medida, en este caso se utilizarían luces LED, un buzzer y una pantalla OLED con las variables medidas.

4. Red embebida: el tablero de control debe estár alojado en un servidor embebido en la ESP-32.

5. Acceso restringido: el tablero de control solo estará disponible para dispositivos conectados a la red Wi-Fi de la Alcaldía.

6. Visualización de información: el tablero debe mostrar valores actuales de cada variable y un histórico reciente en forma de lista o gráfica. 

7. Notificación doble: el sistema debe generar alerta local y alerta en el tablero de control. 

8. Desactivación de alarmas: por medio de el dashboard se debe poder desactivar las alarmas en sitio.

9. Ejecución en tiempo real: las lecturas de sensores y transmición de dataos deben realizarse desde una rutina de interrupción (ISR) o un hilo paralelo para no afectar la respuesta del sistema.

10. Gateway IoT: los datos deben ser transmitidos por un disposisito IoT al gateway desarrollado en una Raspberry Pi. El gateway debe almacenar y procesar estos datos localmente antes de ser enviados a la plataforma en nube.

11. Transmición MQTT: la transmisición de datos entre Dispositivo IoT ↔ Gateway IoT ↔ Plataforma en nube debe ser realizada mediante el protocolo de mensajería MQTT.

12. Plataforma en la nube: la plataforma actuará como suscriptor MQTT para los datos enviados por el gateway IoT y los mostrará en el dashboard de Ubidots en tiempo real.

13. Seguridad de la plataforma en nube: únicamente personal autorizado puede acceder al dashboard en Ubidots.

14. Integración con IA: se debe integrar un módulo de IA que permita generar predicciones o recomendaciones para la toma de decisión.

---

## Restricciones de diseño
Desde el punto de vista económico, se identificaron limitaciones relacionadas con la calidad de los sensores empleados. Aunque los componentes utilizados cumplen con los requisitos mínimos establecidos, la incorporación de sensores de mayor precisión permitiría mejorar la capacidad de detección, generar alertas más tempranas y disminuir la probabilidad de activaciones innecesarias del sistema de alarma.

Asimismo, el sistema presenta restricciones derivadas de las características propias de sus componentes. En primer lugar, los sensores disponibles ofrecen un rango de precisión limitado, lo que puede producir lecturas con cierto nivel de ruido o variabilidad en condiciones ambientales extremas. De manera complementaria, el microcontrolador utilizado dispone de recursos reducidos de procesamiento y memoria, lo que limita la implementación de algoritmos avanzados de análisis y filtrado de datos en tiempo real.

Otro aspecto a considerar es la autonomía energética del dispositivo, la cual depende directamente de la capacidad de la fuente de alimentación seleccionada. Esta condición puede afectar el tiempo de operación continua en zonas donde no exista acceso a redes eléctricas convencionales.

Adicionalmente, la conectividad del sistema presenta restricciones significativas. Por un lado, el servidor embebido instalado en el dispositivo depende de la estabilidad de la red local que este genere, lo que puede limitar el acceso simultáneo de múltiples usuarios y restringir la disponibilidad de los datos en entornos de alta demanda. Por otro lado, al conectarse a la WLAN proporcionada por la alcaldía, el sistema queda sujeto a las condiciones de cobertura, ancho de banda y políticas de seguridad impuestas por la administración de la red, factores que podrían afectar la continuidad del servicio, la velocidad de transmisión de datos y la confiabilidad de las notificaciones. La integración de múltiples sensores en un solo sistema requiere una calibración periódica para asegurar la coherencia de los datos, lo que representa un desafío adicional en términos de mantenimiento.

En MQTT, QoS 0/1 y mensajes retenidos pueden causar pérdidas o datos obsoletos si la red es inestable; calibrar bien keep-alive y asegurar TLS evita desconexiones. En Ubidots, hay límites de tasa y tamaño, autenticación por token y cierta latencia de visualización; conviene versionar variables y usar reintentos con buffer local. La Raspberry Pi es un punto único de fallo: cortes de energía, desgaste de la SD y falta de watchdog/NTP afectan publicación y timestamps; se recomienda fuente estable, imagen de respaldo y políticas de buffer con límites. En conjunto, mantener tópicos consistentes, métricas básicas y hardening de seguridad mejora la resiliencia.

---

## Diseño del sistema IoT
### Diseño preliminar del dispositivo IoT
En la fase previa del challenge se construyó un dispositivo IoT para captar variables ambientales — humedad del suelo, lluvia, inclinación y vibraciones — mediante los sensores Raindrop Detector [4], MPU6050 (acelerómetro) [5], FC-28 (humedad) [6] y SW-420 (vibración) [7]. A diferencia de la iteración anterior, la toma de datos se realiza ahora con una interruption service routine (ISR), lo que mejora el rendimiento y garantiza mediciones en tiempo real: al detectarse un evento en el pin, la ISR toma la muestra de inmediato [10]. Con estos datos se aplica una lógica de fusión que compara y combina variables para determinar el nivel de alerta. En esta primera fase, las alertas se emiten in situ mediante LEDs (rojo, amarillo y verde según el nivel), un buzzer como refuerzo sonoro y una pantalla OLED para la visualización de variables.

Posteriormente se incorporó una ESP32 en modo STA (station) [9], permitiendo el acceso a la WLAN de la Alcaldía (simulada con un hotspot móvil). Así, solo usuarios conectados a esa red pueden acceder al dashboard alojado en un servidor embebido en la propia ESP32. La capa web opera sobre HTTP con handlers para eventos como silenciado y recepción de datos.

Esta iteración añade un gateway IoT basado en Raspberry Pi para almacenamiento y procesamiento local y además como broker MQTT. Se seleccionó Mosquitto [29] y QoS 1 [30] para equilibrar velocidad con confiabilidad en el envío/recepción (aunque no todo dato es crítico, ciertas alertas requieren entrega garantizada). La plataforma IoT que expone los datos y actúa como suscriptor en la arquitectura MQTT es Ubidots, elegida por su facilidad de integración. Como paso final, un módulo de IA analizará la telemetría y generará recomendaciones para la toma de decisiones de las autoridades.

Se optó por threading porque el problema es principalmente de entrada/salida (red con dos clientes MQTT y lecturas/escrituras cortas a SQLite), no de cómputo intensivo. Con hilos podemos mantener, a la vez: (a) las conexiones MQTT vivas sin bloquear el programa, y (b) un “hilo de envío” que vacía con calma la cola de pendientes en la base. La librería Paho MQTT [39], de hecho, ofrece un loop en segundo plano justamente para este caso de uso; y en Python, los hilos funcionan bien cuando la carga es de E/S (mientras un hilo espera a red o disco, el otro avanza) [38]. SQLite permite uso con hilos si se configura correctamente y se respeta el acceso (un hilo para el barrido facilita la vida). En pocas palabras: hilos = UI fluida del puente, sin pérdidas, y sin bloquear nada.

### Diagrama de Bloques
<img width="1303" height="1780" alt="digrama de bloques" src="https://github.com/user-attachments/assets/4313671b-03e2-4106-b8e1-111bec69d5c9" />

### Esquemáticos de interconexión

<img width="1150" height="600" alt="DiagramaConexion" src="https://github.com/user-attachments/assets/78c5a347-5995-4f74-9747-42f59156ad03" />



### Definición de umbrales
Se requirió definir valores de referencia o límites para cada variable medida. Estos umbrales permiten identificar cuándo un cambio en las condiciones del terreno o del clima representa un riesgo real y debe generar una alerta. Establecerlos de forma adecuada asegura que las alarmas no se activen por pequeñas variaciones normales del ambiente, pero sí respondan rápidamente cuando la pendiente, la lluvia o la humedad superen niveles que indiquen posible inestabilidad en el talud. A continuación se describen estos umbrales en una tabla.

#### Tabla de umbrales

| subsistema | constante / regla | valor | significado |
|---|---|---:|---|
| lluvia (intensidad) | RAIN_ADC_DRY | 4000 | lectura ADC en seco (alto) para mapear a 0% mojado |
|  | RAIN_ADC_WET | 1200 | lectura ADC muy mojado (bajo) para mapear a 100% mojado |
|  | RAIN_HOLD_MS | 4000 ms | condición debe sostenerse 4 s para declarar riesgo |
|  | RAIN_RISK_PERCENT | 70 % | umbral de % de lluvia para riesgo si persiste hold |
| lluvia (binario) | RAIN_WET_ADC_THRESH | 1600 | promedio ADC < 1600 ⇒ mojado (con hold) |
| suelo (humedad) | SOIL_WET_ADC_CAP | 1800 | sensor capacitivo: ADC < 1800 ⇒ muy húmedo |
|  | SOIL_WET_ADC_RES | 2800 | sensor resistivo: ADC > 2800 ⇒ muy húmedo |
|  | SOIL_HOLD_MS | 5000 ms | requiere 5 s de humedad sostenida |
| vibración | VIB_WINDOW_MS | 2000 ms | ventana para contar pulsos |
|  | VIB_PULSES_RISK | 3 | ≥3 pulsos en 2 s ⇒ evento relevante |
|  | VIB_HOLD_MS | 3000 ms | mantiene riesgo 3 s tras evento |
| inclinación / IMU | TILT_ABS_DEG_THRESH | 12° | umbral de inclinación absoluta (roll o pitch relativos) |
|  | TILT_RATE_DEG_PER_H | 0.20 °/h | umbral de tasa de cambio lenta |
|  | SHOCK_G_THRESH | 0.80 g | desviación respecto a 1 g para shock/golpe |
|  | IMU_WARMUP_MS | 800 ms | calentamiento antes del baseline |
|  | IMU_BASELINE_MS | 2000 ms | duración de muestreo del baseline |
|  | RATE_MIN_DT_MS | 1000 ms | mínimo Δt entre estimaciones de tasa |
| buzzer | BUZZ_PERIOD_MS | 300 ms | beep on/off cada 300 ms solo en rojo |

#### Justificación de los umbrales

1. Humedad de suelo
Los sensores capacitivos miden la humedad del suelo mediante la constante dieléctrica del suelo, que cambia con la cantidad de agua presente. Son más resistentes a la corrosión y tienen una respuesta más estable frente a sales y condiciones variables del suelo. Los sensores resistivos dependen de la conductividad eléctrica: en suelo húmedo la conductividad sube (resistencia baja) y en suelo seco baja. Estas diferencias justifican usar distintos umbrales (uno bajo para capacitivo, otro alto para resistivo) [6].

2. Sensores de lluvia
Módulos comunes como el YL-83 / FC-37 usan un comparador que produce una salida digital/lógica cuando la placa se moja, y también salida analógica que varía con gotas o cantidad de agua. La señal analógica en seco es alta y cae con precipitación. Para evitar falsos positivos causados por gotas aisladas o ruido, se introduce un período de tiempo mínimo (hold time) durante el cual la condición “mojado” debe mantenerse antes de declarar riesgo [4]. 

3. Vibración
Para distinguir vibraciones relevantes de ruido o eventos aislados, se usan ventanas de muestreo cortas (por ejemplo 2 segundos) y se exige un número mínimo de pulsos (por ejemplo ≥3) durante esa ventana. Esto permite filtrar vibraciones esporádicas que no implican riesgo. Luego se mantiene la señal de “vibración activa” un tiempo extra (hold) para que el sistema considere la vibración en la decisión de riesgo.  

4. Inclinación
   - Los sensores IMU como MPU6050 miden aceleraciones en los ejes: cuando el vector total de aceleración difiere mucho de 1 g, puede indicar choque o movimiento brusco. Esa desviación se usa como umbral de “shock” [5].

   - Los rangos de acelerómetro del MPU6050 pueden configurarse en ±2g, ±4g, ±8g, etc. Para detectar choques más suaves, un umbral de ~0.8 g de desviación con respecto a gravedad es razonable. Referencia: especificaciones del MPU-6000/MPU-6050, sección de detección de movimiento (“Motion Interrupt / Motion Detection”) permiten configurar umbrales de aceleración y duración para distinguir movimiento significativo [5].
 
   - En cuanto al ángulo absoluto, sirve para detectar inclinaciones físicas del objeto o subsuelo, útiles en monitoreo y alertas de deslizamiento. La tasa de cambio (por ejemplo 0.20 °/hora) permite detectar movimientos lentos de “fluencia” o deformación progresiva, aún sin grandes ángulos instantáneos. En varios estudios de monitoreo de deslizamientos se usa la inclinación y su velocidad como indicadores tempranos, aunque los valores exactos dependen del terreno y la sensibilidad del sensor [11].

5. Períodos de hold (persistencia temporal)
Se usan para lluvia, suelo, vibración: asegurar que la condición que indica riesgo se mantenga un cierto tiempo antes de disparar alerta. Esto mitiga ruido, fluctuaciones rápidas, gotas aisladas, variaciones del ADC, etc. En dispositivos de medición ambiental o de sensores baratos es una práctica estándar.

### Código de medición y procesamiento
En este proyecto los sensores entregan valores que suelen variar mucho por ruido eléctrico y condiciones del entorno. Para poder usar esas lecturas de manera confiable se definen parámetros de calibración y también se aplican técnicas de suavizado que reducen las variaciones rápidas.  

A continuación se analiza el código que corresponde a cada uno de los diferentes sensores: lluvia, humedad de suelo, inclinación y vibración. En cada caso se establecen valores de referencia y una lógica para transformar la lectura del sensor en un dato más claro como un porcentaje o una señal de riesgo. Además se analiza el código del dashboard y servidor embebido.

#### Módulo lluvia

Realiza la lectura analógica del sensor de lluvia, aplica un promedio móvil (movingAvg) para suprimir ruido y ofrece dos modos de interpretación: binario (mojado/seco por umbral ADC) o intensidad porcentual 0–100% mapeada entre “seco” y “mojado”. Se utiliza una ventana de persistencia (hold) para no declarar “riesgo por lluvia” ante flujos transitorios de ruido o salpicaduras.

#### Módulo humedad del suelo

Lee el sensor de humedad de suelo (capacitivo o resistivo), suaviza con un promedio móvil y determina condición de “muy húmedo” mediante umbral y persistencia temporal. Esto ayuda a filtrar eventos espurios y a robustecer la señal.

#### Módulo vibración

Cuenta pulsos por interrupción (ISR mínima que solo incrementa un contador) y evalúa la actividad por ventanas deslizantes: cada cierto intervalo se “toma foto” de cuántos pulsos hubo, y si supera un umbral se considera activa durante un periodo de “hold”. Así se detectan vibraciones sostenidas y se evita sensibilidad excesiva a picos aislados.

#### Módulo inclinación

Usa la IMU (MPU6050) para calcular roll y pitch relativos a un baseline calibrado en reposo. Para estimar la “tasa de inclinación” (deg/h) se aplica un filtro EMA a los ángulos y una derivada por ventana fija, con deadband para pequeñas fluctuaciones. El módulo también detecta “choque” por desviación de 1g en el módulo de aceleración.
Es tolerante a la ausencia de IMU: si no se detecta, no bloquea la ejecución y se simula una lectura estática.

#### Módulo server embebido

Configura WiFi en modo estación (STA) y monta un servidor HTTP con tres rutas:

/ sirve el dashboard (HTML/JS/CSS).

/state.json entrega un snapshot ligero del estado (aprox. 5 Hz) generado en el loop.

/silence aplica de inmediato el silencio (10 s) a nivel de hardware.

#### Módulo dashboard

Dashboard de una sola página: pinta KPIs, gráficas tipo sparkline [13] y cajas de históricos debajo de cada gráfica, siguiendo el mismo estilo y formato de tu ejemplo. El cliente hace polling periódico a /state.json. Al pulsar “Silenciar 10 s”, aborta el polling en curso para priorizar la llamada a /silence y, tras una breve pausa, retoma el polling.

#### Módulo de combinación de señales y silencio

Fusiona los riesgos elementales (lluvia, suelo, vibración, inclinación) en un nivel de alerta: 0=VERDE, 1=AMARILLA, 2=ROJA, con lógica simple por conteo. Controla LEDs y buzzer (parpadeo solo en ROJO). Si el sistema está en “silencio”, fuerza siempre “solo LED VERDE” y buzzer apagado, independientemente de los riesgos crudos. Incluye el handler /silence con acción inmediata en hardware. Además para priorizar el silencio se utiliza AbortController() [12] el cual permite acabar con cualquier web request presente, en este caso el request de las variables al dispositivo IoT.

#### Módulo JSON y HTTP

Genera cada ~5 Hz un JSON compacto con el estado actual y lo expone por /state.json. En el loop se atiende server.handleClient() muy frecuentemente para minimizar la latencia del endpoint /silence.

#### Módulo MQTT

### Programación del gateway IoT
#### Módulo MQTT
En el gateway (Raspberry Pi) montamos Mosquitto como punto central de la mensajería y definimos tópicos jerárquicos para la telemetría: site/{label}/state, rainPct, rainRaw, soilRaw, rollRel, pitchRel, tiltRate, vibWin, alert y flags. El dispositivo publica hacia el broker, el cual los almacena y el bridge del gateway reenvía esos tópicos a la plataforma en la nube (Ubidots). La emisión se realiza fuera del bucle principal con un timer de transmisión a ~2 Hz: una ISR levanta un flag (txFlag) y, al detectarlo en loop(), se publica un snapshot JSON compacto en site/{label}/state junto con cada variable en su tópico dedicado. El cliente MQTT mantiene la sesión con mqttClient.loop() y reconecta de forma no bloqueante cuando es necesario; las etiquetas de dispositivo y el host/puerto del broker se parametrizan (DEV_LABEL, MQTT_SERVER, MQTT_PORT) para facilitar despliegue.

#### Módulo de almacenamiento de datos (Redactado con IA)
El módulo de almacenamiento implementa un buffer persistente basado en SQLite para asegurar que ningún dato se pierda ante caídas del enlace a Ubidots o reinicios del proceso. Cada lectura que llega desde el broker MQTT local se inserta inmediatamente en la tabla readings con un id autoincremental, un ts_ms (timestamp en milisegundos), el payload original (JSON serializado) y un flag sent=0. Al intentar publicar en Ubidots, si la operación es exitosa, se actualiza el registro a sent=1. En paralelo, un hilo dedicado recorre periódicamente las filas no enviadas (sent=0) y las reintenta publicar por orden ascendente de id (política FIFO), respetando parámetros de lote (BATCH_SIZE) y pausa (SEND_INTERVAL). Esta arquitectura separa claramente la ingesta de datos de su entrega, lo que aumenta la tolerancia a fallos (si Ubidots está caído, el sistema sigue acumulando lecturas) y preserva el orden en la transmisión. Al almacenar el payload completo como texto, el diseño mantiene trazabilidad total: cualquier campo original puede reanalizarse o migrarse en el futuro sin necesidad de cambiar el esquema de la tabla.

#### Módulo de procesamiento de datos (Redactado con IA)
El procesamiento de datos se organiza en dos capas: transformación y enriquecimiento. La fase de transformación toma el JSON crudo entrante y lo mapea al formato de variables de Ubidots mediante to_ubidots_payload: normaliza nombres (rainPct → rain_pct, etc.), convierte booleanos a enteros (0/1) para facilitar su gráfica e incluye la variable state con el contexto completo del mensaje. Esta última decisión permite que en el dashboard o en análisis posteriores se conserven todas las señales originales, aportando auditoría y contexto sin contaminar el esquema de variables primarias. La fase de enriquecimiento se activa de forma condicionada por el nivel de alerta y un debounce temporal, para evitar ruido y costos innecesarios: cuando procede, se construye un prompt estructurado con las métricas clave (lluvia, suelo, inclinación, vibración, choque) y se consulta un modelo de OpenAI que devuelve un objeto JSON con level, text y actions. El sistema normaliza la respuesta y la publica en Ubidots tanto como nivel numérico (rec_level) como mensaje accionable (recommendation con contexto). Con esto, el módulo de procesamiento no solo entrega telemetría limpia y consistente, sino también inteligencia operativa lista para usarse en paneles y alertamiento.

### Programación de la plataforma IoT en nube

### Librerías
_Resumen_: A continuación se listan las librerías empleadas y su rol principal en el sistema (conectividad, sensores, visualización y procesamiento).

* `WiFi.h` (ESP32 Arduino Core) — Manejo de la pila Wi-Fi (STA) para conectividad 802.11. [14]
* `WebServer.h` — Servidor HTTP/1.1 embebido para exponer `/`, `/data.json`, `/silence`, `/calibrate`. [15]
* `Wire.h` — Control del bus **I²C** hardware (MPU6050 en SDA=21, SCL=22). [16]
* `U8g2lib.h` — Render en OLED SSD1306; aquí usa **I²C por software** (SCL=26, SDA=25). [17]
* `Adafruit_MPU6050.h` + `Adafruit_Sensor.h` — Driver y abstracción de la IMU **MPU-6050** (lecturas por I²C). [18]
* `movingAvg.h` — Filtro de **promedio móvil** para suavizado de señales (lluvia/suelo). [8]
* `driver/adc.h` + `esp_adc_cal.h` (ESP-IDF) — Control/Calibración del ADC del ESP32. [19]
* `PubSubClient` — Librería estándar para trabajar la comunicación MQTT. [28]
* `json` — Serialización y deserialización de payloads (lecturas del sensor y mensajes a Ubidots). [31]
* `os` — Lectura de **variables de entorno** para configurar el bridge sin tocar código (hosts, puertos, tokens, rutas). [32]
* `re` — Extracción **robusta** de bloques JSON desde respuestas de texto (fallback cuando el modelo no responde “solo JSON”). [33]
* `signal` — Manejo de **SIGINT/SIGTERM** para apagado ordenado: detiene hilos, cierra MQTT y la base de datos. [34]
* `sqlite3` — **Buffer persistente** de lecturas (cola FIFO con `sent=0/1`) para tolerar desconexiones del broker remoto. [35]
* `ssl` — **TLS** para MQTT seguro con Ubidots (validación de certificado cuando el puerto es 8883). [36]
* `time` — Marcas de tiempo (ms) para las lecturas, temporizadores de backoff y **debounce** del motor de recomendaciones. [37]
* `threading` — Hilo dedicado **sender** (DB→Ubidots) que reintenta publicaciones sin bloquear la ingesta MQTT. [38]
* `paho.mqtt.client` — Cliente **MQTT**: [39]  
  - Cliente “local” (suscriptor) para recibir lecturas del tópico `LOCAL_TOPIC`.  
  - Cliente “ubi” (publicador) para enviar variables a **Ubidots**; callbacks de conexión/desconexión y `publish` con QoS.  
* `openai.OpenAI` — Cliente de **OpenAI** para generar recomendaciones operativas (estructura `{level, text, actions}`) a partir del estado. [40]

### Interfaces
_Resumen_: Se describen las interfaces de comunicación y hardware utilizadas (red, web, buses, GPIO, temporizadores), con los pines y puntos clave para integrar sensores/actuadores y el dashboard web.

* Wi-Fi (IEEE 802.11) – Modo STA  
  Conexión a una WLAN en modo estación y servicio del dashboard vía HTTP en el puerto 80 [21].

* HTTP/1.1 sobre TCP/IP  
  API local:  
  `GET /` (dashboard HTML), `GET /data.json` (telemetría JSON),  
  `POST /silence?ms=...` (silenciar buzzer/LEDs), `POST /calibrate` (recalibrar IMU).  
  Implementado con el servidor HTTP del ESP32 (Arduino core) [22].

* I²C (Inter-IC)  
  - I²C hardware para IMU: `Wire.begin(21,22);` (SDA=21, SCL=22), pines configurables en el core Arduino-ESP32 [23].  
  - I²C por software para OLED (U8g2): constructor SW_I2C con `SCL=26`, `SDA=25` según la referencia de U8g2 [24].

* GPIO + ISR (vibración)  
  Detección de pulsos digitales con interrupción externa mediante `attachInterrupt(pin, isr, mode)`; modos RISING/FALLING/CHANGE soportados en Arduino-ESP32 [25].

* Temporizador hardware + ISR (muestreo determinista)  
  Temporizador periférico configurado con `timerBegin`, `timerAttachInterrupt`, `timerAlarmWrite` para disparar cada 50 ms (20 Hz) una bandera `sampleFlag` que sincroniza la lectura de ADC e IMU [26].

* ADC (sensores analógicos)  
  Lluvia en `PIN_RAIN_AO=34` y suelo en `PIN_SOIL_AO=35`. GPIO 32–39 pertenecen a ADC1; resolución de 12 bits y soporte de atenuación (p. ej., 11 dB) con calibración mediante `esp_adc_cal` [27].

* GPIO (actuadores)  
  LEDs (rojo/amarillo/verde) y buzzer con control activo-bajo/alto vía utilitarios del proyecto.

* UART (Serial)  
  Logs a 115200 bps y comando `c` para recalibración manual; uso del periférico UART del ESP32 conforme a la guía de ESP-IDF [20].

---

# Experimentación
## Configuración experimental
### Simulación
Para la simulación se opto utilizar la aplicación wokwi, por medio de esta se verificaron conexiones y funcionalidades básicas del dispositivo. Infortunadamente, no todos los ocmponentes utilizados se encontaban en la aplicación. Asimismo la conectividad estaba bloqueada detrás de un aplicación de pago, se intentó mediante una aplicación tercera y Windows Defender alertó por su uso. Por ello se utilizaron los sensores y componentes que se encontraron.
<img width="840" height="643" alt="image" src="https://github.com/user-attachments/assets/1af66f2b-1ce0-4e6d-b284-4e7dd869f633" />

## Física
Para la experimentación física se realizó una maqueta con el fin de simular los movimientos de inclinación de tierra. Al tirar de la parte de atrás se sube la plataforma haciendo que la tierra se mueva y el dispositivo IoT detecte las variables planteadas.

<img width="600" height="1000" alt="image" src="https://github.com/user-attachments/assets/da5be759-65c9-4ffa-9f63-24e567ceebd3" />
<img width="600" height="1000" alt="image" src="https://github.com/user-attachments/assets/2f2a0087-a550-4ec8-97e8-e27ac1365c7a" />
<img width="600" height="1000" alt="image" src="https://github.com/user-attachments/assets/e9e93f10-4dfa-48b2-93fc-cf6f205b6303" />

## Resultados
El dispositivo IoT se conecta al nuevo gateway implementado en una Raspberry Pi, accesible en la red local como admin@deslizamientos.local. La comunicación entre el dispositivo y el gateway se realiza vía MQTT. El gateway persiste la telemetría en una base de datos SQLite y, mediante un script en Python, consulta los registros pendientes, los reenvía al dashboard de Ubidots y marca cada fila como enviada (flag = 1) tras la confirmación. En paralelo, el sistema genera un prompt para ChatGPT que, con base en los datos más recientes, produce una recomendación operativa para el agente responsable del dashboard.

## Análisis de resultados (redacción apoyada por IA)

La solución propuesta cumple con los requisitos 10 y 11 al usar una Raspberry Pi como gateway que almacena en SQLite y procesa antes de reenviar, con mensajería MQTT y QoS 1 entre dispositivo, gateway y nube; el 12 se alinea con Ubidots como suscriptor y dashboard casi en tiempo real, aunque conviene vigilar latencias y el mapeo estable de variables; el 13 requiere reforzar controles de acceso (tokens rotados, roles, 2FA) y TLS/ACL en Mosquitto; el 14 avanza con un módulo de IA que genera recomendaciones, sin embargo, se podría añadir más a este módulo, como por ejemplo predicciones. Operativamente, asegura idempotencia por posibles duplicados de QoS 1, marca “enviado = 1” solo tras confirmación y registra timestamp y reintentos; mantén la sesión con mqttClient.loop(), reconexión no bloqueante y bridge documentado con tópicos versionados. Para robustez, añade watchdogs (systemd) para Mosquitto y el script Python, rotación de logs, retención/limpieza de SQLite y buffer offline con límites y backoff. Mejora observabilidad con métricas de reconexiones, confirmaciones, lag hacia la nube y tamaño de cola, en un panel técnico separado. Con estos ajustes de seguridad, resiliencia y trazabilidad de IA, la arquitectura queda lista para pruebas de campo y escalado controlado. Por último gracias a Ubidots la accesisibilidad a nivel de país es posible mientras un administrador de acceso al dashboard.


---

# Retos presentados
Un reto presentado fue compactar el prototipo del dispotsitivo IoT, haciendo más pequeño el espacio que ocupa para facilitar su uso. Además se presentaron problemas al momento de programar el gateway ya quqe en ocasiones se observaron fallos por la SD, sin embargo, con prueba y error fueron solucionados. Además la conexión entre el gateway y ubidots presentó ligeros problemas por la token de acceso, sin embargo, revisando y probando con las variables de entorno se pudo solucionar.

---

# Conclusiones
El dispositivo IoT para la detección de deslizamientos de tierra logró consolidar exitosamente una arquitectura integral IoT que permite la captura, transmisión y visualización remota de datos ambientales relevantes. Los sensores recopilan la información localmente, y aunque inicialmente se disponía de una interfaz web local mediante protocolo HTTP, esta solución resultó limitada en términos de accesibilidad remota y monitoreo continuo.

Para superar dicha limitación, se implementó una Raspberry Pi 5 como gateway inteligente, que cumple las funciones de broker MQTT y puente hacia la nube. Este gateway recibe la telemetría desde la ESP32, la almacena temporalmente en una base de datos SQLite, y posteriormente la reenvía a Ubidots, donde los datos se visualizan en tiempo real a través de un dashboard accesible desde cualquier ubicación.

Gracias a esta integración, el sistema ofrece una comunicación confiable y trazable entre dispositivo, gateway y nube, permitiendo monitorear y generar alertas operativas en línea, aunque con una leve latencia inherente al proceso de reenvío y actualización. Además, la arquitectura facilita la incorporación de módulos de inteligencia artificial, los cuales pueden analizar las tendencias de los datos y ofrecer recomendaciones predictivas o preventivas al operador del sistema.

En términos generales, el proyecto demuestra la viabilidad técnica y operativa de una solución IoT aplicada a la gestión temprana de riesgos por deslizamientos de tierra. Asimismo, establece una base sólida para futuras mejoras, como la optimización de la latencia, la implementación de seguridad avanzada (TLS, ACL, rotación de tokens) y la ampliación del módulo de IA hacia un enfoque predictivo más robusto.

---

# Anexos
## Código fuente

```cpp

/*
  ESP32 – Alerta de deslizamientos (IMU, lluvia, suelo, vibración)
  ----------------------------------------------------------------------------
  - Dashboard web sin recarga (canvas + cajas de históricos bajo cada gráfica)
  - Silencio prioritario: al pulsar "Silenciar 10 s" (GET /silence)
  - Sensores: lluvia (ADC), suelo (ADC), vibración (digital), inclinación (IMU)
  - Exporta estado liviano en /state.json (≈5 Hz), sin recargar la página
  ----------------------------------------------------------------------------
*/

#include <WiFi.h>
#include <WebServer.h>
#include <Wire.h>
#include <Adafruit_MPU6050.h>
#include <Adafruit_Sensor.h>
#include <U8g2lib.h>
#include <movingAvg.h>
#include <math.h>

//====================== MQTT (Mosquitto) ======================//
// (BLOQUE AÑADIDO) Cliente MQTT no bloqueante con publicación por ISR->flag
#include <PubSubClient.h>
#define MQTT_HOST "deslizamientos.local"    // Hostname mDNS de la Raspberry Pi
#define MQTT_PORT 1883                   // Puerto Mosquitto por defecto
#define MQTT_USER "admin"                // Usuario MQTT (ajústalo si corresponde)
#define MQTT_PASS "admin"                     // Password MQTT si aplica (dejar "" si no)

WiFiClient    mqttNet;                   // Transporte TCP sobre WiFi
PubSubClient  mqttClient(mqttNet);       // Cliente MQTT
const char*   MQTT_TOPIC_STATE = "deslizamientos/state";
const char*   MQTT_TOPIC_SILENCE = "deslizamientos/cmd/silence"; 

// Timer HW dedicado a publicación (1 Hz) -> ISR mínima: levanta flag
hw_timer_t* mqttTimer = nullptr;
volatile bool mqttFlag = false;
void IRAM_ATTR onMqttTimer(){ mqttFlag = true; }

// ID de cliente y rutina de conexión/reintento no bloqueante
static String mqttClientId;

// Callback MQTT para comandos (NUEVO)
void onMqttMsg(char* topic, byte* payload, unsigned int len){
  if(strcmp(topic, MQTT_TOPIC_SILENCE)==0){
    // Admite: "1" (segundos), "10" (seg), o JSON {"ms":10000}
    unsigned long ms = 10000UL;
    if(len){
      String s; s.reserve(len);
      for(unsigned int i=0;i<len;i++) s += (char)payload[i];
      s.trim();
      if(s.length()){
        if(s[0]=='{'){ // JSON muy simple
          int p = s.indexOf("\"ms\"");
          if(p>=0){
            p = s.indexOf(':', p);
            if(p>0){
              unsigned long tmp = (unsigned long) s.substring(p+1).toInt();
              if(tmp>0) ms = tmp;
            }
          }
        }else{
          long sec = s.toInt();
          if(sec>0) ms = (unsigned long)sec*1000UL;
        }
      }
    }

    // Activa ventana de silencio (igual que /silence)
    silenceUntil = millis() + ms;
    buzzerOn=false; BUZZER_OFF();
    digitalWrite(PIN_LED_RED,LOW);
    digitalWrite(PIN_LED_YELLOW,LOW);
    digitalWrite(PIN_LED_GREEN,HIGH);
  }
}

// Intenta (re)conexión rápida y atiende loop interno (no bloqueante)
void ensureMqtt(){
  if(!mqttClient.connected()){
    if(mqttClientId.length()==0){
      mqttClientId = "esp32-desliz-" + String((uint32_t)ESP.getEfuseMac(), HEX);
    }
    mqttClient.setServer(MQTT_HOST, MQTT_PORT);
    bool ok = false;
    if (strlen(MQTT_USER) || strlen(MQTT_PASS)) {
      ok = mqttClient.connect(mqttClientId.c_str(), MQTT_USER, MQTT_PASS);
    } else {
      ok = mqttClient.connect(mqttClientId.c_str());
    }
    if(ok){
      mqttClient.subscribe(MQTT_TOPIC_SILENCE, 1);  // <-- NUEVO
    // Si falla, simplemente no bloquea; reintenta en próximas vueltas.
    (void)ok;
  }
  mqttClient.loop(); // Mantenimiento interno (pings, ack, etc.)
}
//====================== FIN MQTT (Mosquitto) ==================//


//=============================================================================
// 1) CONFIGURACIÓN GENERAL (WiFi, pines, constantes, filtros)
//=============================================================================

//--- WiFi (STA) ---------------------------------------------------------------
#define WIFI_SSID "Juandi"
#define WIFI_PASS "12345678"

//--- Sensores/Umbrales --------------------------------------------------------
#define RAIN_MODE_BINARY 0            // 0=intensidad %, 1=binario
enum SoilType { CAPACITIVE, RESISTIVE };
const SoilType SOIL_SENSOR_TYPE = CAPACITIVE;

//--- Pines (ESP32 DevKit V1) --------------------------------------------------
const int PIN_RAIN_AO    = 34;
const int PIN_SOIL_AO    = 35;
const int PIN_VIB_DO     = 4;
const int PIN_LED_RED    = 12;
const int PIN_LED_YELLOW = 13;
const int PIN_LED_GREEN  = 27;
const int PIN_BUZZER     = 14;

//--- Buzzer activo-bajo -------------------------------------------------------
#define BUZZER_ACTIVE_LOW 0
inline void BUZZER_WRITE(bool on){ digitalWrite(PIN_BUZZER, BUZZER_ACTIVE_LOW ? !on : on); }
inline void BUZZER_OFF(){ BUZZER_WRITE(false); }
inline void BUZZER_ON(){  BUZZER_WRITE(true);  }

//--- Objetos de hardware/librerías -------------------------------------------
Adafruit_MPU6050 mpu;
U8G2_SSD1306_128X64_NONAME_F_SW_I2C oled(U8G2_R0, 26, 25, U8X8_PIN_NONE);

//--- Promedios móviles (ruido ADC) -------------------------------------------
movingAvg rainAvg(10), soilAvg(10);

//--- Umbrales de lluvia y suelo ----------------------------------------------
int RAIN_ADC_DRY = 4000;                // lluvia: seco ≈ alto ADC
int RAIN_ADC_WET = 1200;                // lluvia: muy mojado ≈ bajo ADC
const uint32_t RAIN_HOLD_MS = 4000;     // persistencia para marcar riesgo
const int RAIN_WET_ADC_THRESH = 1600;   // umbral binario

const int SOIL_WET_ADC_CAP = 1800;      // suelo capacitivo: <1800 muy húmedo
const int SOIL_WET_ADC_RES = 2800;      // suelo resistivo:  >2800 muy húmedo
const uint32_t SOIL_HOLD_MS = 5000;

//--- Vibración (ventanas deslizantes) ----------------------------------------
volatile uint32_t vibPulses = 0;        // ISR mínima: solo cuenta pulsos
void IRAM_ATTR vibISR(){ vibPulses++; }
const uint32_t VIB_WINDOW_MS=2000;
const uint32_t VIB_PULSES_RISK=3;
const uint32_t VIB_HOLD_MS=3000;

//--- Inclinación / tasa robusta ----------------------------------------------
float ROLL_OFFS=0.0f, PITCH_OFFS=0.0f;  // baseline de orientación
const float TILT_ABS_DEG_THRESH = 12.0f;
const float TILT_RATE_DEG_PER_H  = 5.0f;
const float SHOCK_G_THRESH       = 0.80f;
const uint32_t IMU_WARMUP_MS     = 800;
const uint32_t IMU_BASELINE_MS   = 2000;

const uint32_t RATE_WIN_MS        = 5000;    // ventana para derivada
const float    ANGLE_DEADBAND_DEG = 0.05f;   // ignora saltos muy pequeños
const float    EMA_TAU_MS         = 4000.0f; // constante tiempo EMA (ms)

//=============================================================================
// 2) ESTADO DE EJECUCIÓN (timers, flags, salidas, variables expuestas)
//=============================================================================

//--- Buzzer (parpadeo solo en ROJO) ------------------------------------------
bool buzzerOn=false;
unsigned long lastBuzzToggle=0;
const uint32_t BUZZ_PERIOD_MS=300;

//--- Muestreo por timer HW (ISR mínima: flag) --------------------------------
hw_timer_t* sampleTimer=nullptr;
volatile bool sampleFlag=false;
void IRAM_ATTR onSampleTimer(){ sampleFlag=true; }

//--- Variables de muestreo ----------------------------------------------------
int   rainRaw=0, soilRaw=0;
float rainAvgVal=0.0f, soilAvgVal=0.0f;
sensors_event_t lastA,lastG,lastT;

//--- Tasa de inclinación (estado de filtro) ----------------------------------
static float g_tiltRateDegPerHour=0.0f;
static float emaRoll=0.0f, emaPitch=0.0f;
static bool  emaInit=false;
static unsigned long lastEmaMs=0, lastRateWinTick=0;
static float lastEmaRoll=0.0f, lastEmaPitch=0.0f;

//--- Ventana de silencio (fin en millis) -------------------------------------
volatile unsigned long silenceUntil=0;

//--- Servidor HTTP y estado actual exportado ---------------------------------
WebServer server(80);

volatile int   cur_rainRaw=0, cur_soilRaw=0;
volatile float cur_rainPct=0.0f, cur_rollRel=0.0f, cur_pitchRel=0.0f, cur_tiltRate=0.0f;
volatile bool  cur_rainRisk=false, cur_soilRisk=false, cur_vibRisk=false, cur_tiltRisk=false, cur_shock=false;
volatile uint8_t  cur_alert=0; // 0=VERDE, 1=AMARILLA, 2=ROJA
volatile uint32_t cur_vibLastWin=0;

//--- Snapshot JSON para /state.json (ligero ~5 Hz) ---------------------------
static String lastStateJson;
unsigned long lastStateMs=0;
const uint32_t STATE_PERIOD_MS=200; // 5 Hz

//--- Utilidades internas ------------------------------------------------------
inline bool wrapAfter(unsigned long t){ return (long)(t - millis()) > 0; }
float clampf(float v, float lo, float hi){ return (v<lo)?lo:((v>hi)?hi:v); }
void computeAngles(const sensors_event_t& a, float& rollDeg, float& pitchDeg){
  float ax=a.acceleration.x, ay=a.acceleration.y, az=a.acceleration.z;
  rollDeg  = atan2f(ay, az) * 180.0f / PI;
  pitchDeg = atan2f(-ax, sqrtf(ay*ay + az*az)) * 180.0f / PI;
}
float mapWetPercentFromADC(int adc, int dryADC, int wetADC){
  if(wetADC>=dryADC) wetADC=dryADC-1;
  adc=constrain(adc, wetADC, dryADC);
  float pct=(float)(dryADC - adc) / (float)(dryADC - wetADC) * 100.0f;
  return clampf(pct, 0, 100);
}
void calibrateIMU(){
  // Toma baseline de roll/pitch en reposo. Reinicia filtros de tasa.
  Serial.println("Calibrando IMU...");
  unsigned long t0=millis(); while(millis()-t0<IMU_WARMUP_MS){ delay(5); }
  const int N=200; double sumR=0,sumP=0;
  for(int i=0;i<N;i++){
    sensors_event_t a,g,t; mpu.getEvent(&a,&g,&t);
    float r,p; computeAngles(a,r,p); sumR+=r; sumP+=p;
    delay(IMU_BASELINE_MS/N);
  }
  ROLL_OFFS=(float)(sumR/N); PITCH_OFFS=(float)(sumP/N);
  emaInit=false; g_tiltRateDegPerHour=0.0f;
}

//=============================================================================
// 3) INTERFAZ WEB: HTML (con gráficas y cajas de históricos)
//=============================================================================
static const char INDEX_HTML[] PROGMEM = R"HTML(
<!DOCTYPE html><html lang="es"><head><meta charset="utf-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>IoT Deslizamientos</title>
<style>
:root{--bg:#0b0e10;--card:#12161a;--accent:#41d1b6;--ok:#18b26b;--warn:#f9c846;--danger:#ff5d57;--text:#e7eef5}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--text);font-family:system-ui,Segoe UI,Roboto}
.header{padding:12px 16px;border-bottom:1px solid #1c2229;display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.badge{padding:4px 10px;border-radius:999px;font-weight:700}
.state-0{background:rgba(24,178,107,.15);color:var(--ok)}
.state-1{background:rgba(249,200,70,.15);color:var(--warn)}
.state-2{background:rgba(255,93,87,.15);color:var(--danger)}
.small{font-size:12px;color:#9fb1c4}
.btn{appearance:none;border:0;padding:8px 12px;border-radius:10px;color:#081217;background:var(--accent);font-weight:800;cursor:pointer}
.grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px;padding:14px}
.card{background:var(--card);border:1px solid #1c2229;border-radius:14px;padding:12px}
.kpi{font-size:28px;font-weight:800;margin:6px 0}
canvas{width:100%;height:80px;background:linear-gradient(180deg,#12161a,#101418)}
/* Cajas de históricos bajo cada gráfica (como tu formato) */
.data{margin-top:8px;font-family:ui-monospace,Consolas,monospace;font-size:12px;
      background:#0e1318;border:1px solid #1d242c;border-radius:10px;padding:8px;
      max-height:120px;overflow:auto;white-space:nowrap}
@media (max-width:800px){.grid{grid-template-columns:1fr}}
</style>
</head><body>
  <div class="header">
    <strong>IoT Deslizamientos</strong>
    <span id="state" class="badge state-0">VERDE</span>
    <!-- (Se quitó la hora al lado del botón) -->
    <button id="silence" class="btn" title="Silenciar 10 s">Silenciar 10 s</button>
    <span id="silenceLeft" class="small"></span>
  </div>

  <div class="grid">
    <div class="card">
      <div class="kpi"><span id="rainPct">0</span>% lluvia — ADC <span id="rainRaw">0</span></div>
      <canvas id="cRain"></canvas>
      <div class="data" id="dRain"></div>
    </div>
    <div class="card">
      <div class="kpi">Suelo ADC <span id="soilRaw">0</span> — <span id="soilState">OK</span></div>
      <canvas id="cSoil"></canvas>
      <div class="data" id="dSoil"></div>
    </div>
    <div class="card">
      <div class="kpi"><span id="tiltRate">0.00</span>°/h — roll <span id="roll">0</span>°, pitch <span id="pitch">0</span>° — choque: <span id="shock">no</span></div>
      <canvas id="cTilt"></canvas>
      <div class="data" id="dTilt"></div>
    </div>
    <div class="card">
      <div class="kpi"><span id="vib">0</span> pulsos — <span id="vibState">OK</span></div>
      <canvas id="cVib"></canvas>
      <div class="data" id="dVib"></div>
    </div>
  </div>

<script>
//------------------ Referencias DOM ------------------
const S=s=>document.querySelector(s);
const stateEl=S("#state");
const btnSil=S("#silence");
const silInfo=S("#silenceLeft");
const rainPctEl=S("#rainPct"), rainRawEl=S("#rainRaw");
const soilRawEl=S("#soilRaw"), soilStateEl=S("#soilState");
const rollEl=S("#roll"), pitchEl=S("#pitch"), tiltRateEl=S("#tiltRate"), shockEl=S("#shock");
const vibEl=S("#vib"), vibStateEl=S("#vibState");
const cRain=S("#cRain"), cSoil=S("#cSoil"), cTilt=S("#cTilt"), cVib=S("#cVib");
const dRain=S("#dRain"), dSoil=S("#dSoil"), dTilt=S("#dTilt"), dVib=S("#dVib");

//------------------ Historial en cliente ------------------
const HIST_MAX=120; // ~2 minutos a 5 Hz dibujando, pero contenido es lo último recibido
const hist={rainPct:[], soilRaw:[], vib:[], tiltRate10:[], shock:[]};

//------------------ Control de polling (priorizar /silence) ------------------
let pollCtl = new AbortController();
let pollTimer = null;

//------------------ Graficación tipo sparkline ------------------
function drawSpark(canvas,data,min,max){
  const d=canvas.getContext("2d"), w=canvas.width=canvas.clientWidth, h=canvas.height=canvas.clientHeight;
  d.clearRect(0,0,w,h); if(!data.length) return;
  const n=data.length, dx=w/Math.max(1,n-1);
  d.beginPath();
  for(let i=0;i<n;i++){
    const v=data[i], t=(v-min)/(max-min||1), y=h - t*h, x=i*dx;
    i?d.lineTo(x,y):d.moveTo(x,y);
  }
  d.lineWidth=2; d.strokeStyle="#41d1b6"; d.stroke();
}

//------------------ Cajas de datos (históricos bajo cada gráfica) ------------------
function updateDataBox(box, arr, mapFn){
  const text = mapFn ? arr.map(mapFn).join(", ") : arr.join(", ");
  box.textContent = text;
  box.scrollLeft = box.scrollWidth;
}

//------------------ UI de estado/contador silencio ------------------
function setBadge(level){
  const names=["VERDE","AMARILLA","ROJA"], cls=["state-0","state-1","state-2"];
  stateEl.textContent=names[level]||"—";
  stateEl.className="badge "+(cls[level]||"state-0");
}
function setSil(ms){
  if(ms>0){ btnSil.disabled=true; silInfo.textContent="Silenciado: "+Math.ceil(ms/1000)+" s"; }
  else    { btnSil.disabled=false; silInfo.textContent=""; }
}
function clampLen(a,max){ while(a.length>max) a.shift(); }

//------------------ Pull periódico del estado ------------------
async function pullState(){
  try{
    const r=await fetch("/state.json",{cache:"no-store", signal: pollCtl.signal});
    const j=await r.json();

    // Estado global + silencio
    setBadge(j.alertEff);
    setSil(j.silenceLeft||0);

    // KPIs instantáneas
    rainPctEl.textContent = j.rainPct.toFixed(0);
    rainRawEl.textContent = j.rainRaw;
    soilRawEl.textContent = j.soilRaw;
    soilStateEl.textContent= j.soilRisk?"HÚMEDO (RIESGO)":"OK";
    rollEl.textContent    = j.rollRel.toFixed(1);
    pitchEl.textContent   = j.pitchRel.toFixed(1);
    tiltRateEl.textContent= j.tiltRate.toFixed(2);
    shockEl.textContent   = j.shock?"sí":"no";
    vibEl.textContent     = j.vibWin;
    vibStateEl.textContent= j.vibRisk?"ACTIVA":"OK";

    // Históricos en cliente (alimentan gráficas + cajas .data)
    hist.rainPct.push(Math.round(j.rainPct));
    hist.soilRaw.push(j.soilRaw);
    hist.vib.push(j.vibWin);
    hist.tiltRate10.push(Math.round(j.tiltRate*10));
    hist.shock.push(j.shock?1:0);
    clampLen(hist.rainPct,HIST_MAX); clampLen(hist.soilRaw,HIST_MAX);
    clampLen(hist.vib,HIST_MAX);     clampLen(hist.tiltRate10,HIST_MAX);
    clampLen(hist.shock,HIST_MAX);

  
    drawSpark(cRain, hist.rainPct, 0, 100);
    const minSoil=Math.min(...hist.soilRaw), maxSoil=Math.max(...hist.soilRaw);
    drawSpark(cSoil, hist.soilRaw, minSoil, maxSoil);
    drawSpark(cTilt, hist.tiltRate10, 0, Math.max(1,...hist.tiltRate10));
    drawSpark(cVib,  hist.vib, 0, Math.max(1,...hist.vib));

    // Cajas de históricos 
    updateDataBox(dRain, hist.rainPct);
    updateDataBox(dSoil, hist.soilRaw);
    updateDataBox(dTilt, hist.tiltRate10, v => (v/10).toFixed(1));
    updateDataBox(dVib,  hist.vib);
  }catch(e){ /* si fue abort() por prioridad de /silence, está OK */ }
}

//------------------ Control de ciclo de polling ------------------
function startPolling(){
  if(pollTimer) clearInterval(pollTimer);
  pollCtl = new AbortController();
  pollTimer = setInterval(pullState, 200); // ~5 Hz
  pullState();
}
function stopPolling(){
  try{ pollCtl.abort(); }catch(e){}
  if(pollTimer){ clearInterval(pollTimer); pollTimer=null; }
}

//------------------ Botón de silencio (prioritario) ------------------
btnSil.addEventListener("click", async ()=>{
  // Para priorizar /silence: detén y ABORTA cualquier /state.json en curso
  stopPolling();

  // Feedback local inmediato
  setBadge(0);
  setSil(10000);

  // Disparo del silencio en el firmware (GET para evitar preflight)
  try{ await fetch("/silence",{method:"GET", cache:"no-store"}); }catch(e){}

  // Reanuda polling tras breve margen
  setTimeout(startPolling, 120);
});

// Arranque del polling
startPolling();
</script>
</body></html>
)HTML";

//=============================================================================
// 4) HANDLERS HTTP (dashboard, estado, silencio)
//=============================================================================

void handleRoot(){
  // Sirve el HTML del dashboard. Se usa CONTENT_LENGTH_UNKNOWN para stream.
  server.setContentLength(CONTENT_LENGTH_UNKNOWN);
  server.send(200, "text/html; charset=utf-8", "");
  server.sendContent_P(INDEX_HTML);
  server.sendContent("");
}

void handleState(){
  // Entrega el último snapshot JSON generado por el loop (bajo carga es estable).
  server.sendHeader("Cache-Control","no-store");
  server.sendHeader("Connection","close");
  if(!lastStateJson.length()){
    server.send(200, "application/json; charset=utf-8", "{\"ts\":0}");
    return;
  }
  server.send(200, "application/json; charset=utf-8", lastStateJson);
}

void handleSilence(){
  // Silencio prioritario: fija ventana 10 s y actúa en HARDWARE al instante.
  const unsigned long ms=10000UL;
  silenceUntil = millis() + ms;

  // Efecto visible/sonoro inmediato: SOLO VERDE + buzzer OFF
  buzzerOn=false; BUZZER_OFF();
  digitalWrite(PIN_LED_RED,LOW);
  digitalWrite(PIN_LED_YELLOW,LOW);
  digitalWrite(PIN_LED_GREEN,HIGH);

  // Respuesta mínima y cierre de conexión (latencia baja)
  server.sendHeader("Cache-Control","no-store");
  server.sendHeader("Connection","close");
  server.send(204); // No Content
}
//===================== OLED =====================//
  void drawOLED(uint8_t alertEff, float rainPct, int soilRaw, float rollRel, float pitchRel, float tiltRate, uint32_t vibWin, bool shock){
    oled.clearBuffer(); oled.setFont(u8g2_font_6x12_tf);
    const char* st=(alertEff==2?"ROJA":(alertEff==1?"AMARILLA":"VERDE"));
    oled.setCursor(0,12); oled.print("Estado: "); oled.print(st);
    oled.setCursor(0,24); oled.print("Lluvia: "); oled.print((int)rainPct); oled.print("%");
    oled.setCursor(0,36); oled.print("Suelo ADC: "); oled.print(soilRaw);
    oled.setCursor(0,48); oled.print("Tilt r/p: "); oled.print(rollRel,1); oled.print("/"); oled.print(pitchRel,1); oled.print(" deg");
    oled.setCursor(0,60); oled.print("Rate: "); oled.print(tiltRate,2); oled.print("°/h  V:"); oled.print((unsigned long)vibWin);
    if(shock){ oled.drawBox(120,2,6,6); }
    oled.sendBuffer();
}


//=============================================================================
// 5) SETUP: pines, IMU, OLED, promedios, timer, WiFi, rutas web
//=============================================================================

void setup(){
  Serial.begin(115200); delay(150);

  //--- GPIO básicos -----------------------------------------------------------
  analogReadResolution(12);
  pinMode(PIN_LED_RED,OUTPUT); pinMode(PIN_LED_YELLOW,OUTPUT); pinMode(PIN_LED_GREEN,OUTPUT);
  pinMode(PIN_BUZZER,OUTPUT); BUZZER_OFF();
  pinMode(PIN_VIB_DO, INPUT_PULLDOWN);
  attachInterrupt(digitalPinToInterrupt(PIN_VIB_DO), vibISR, RISING);

  //--- IMU ---------------------------------------
  Wire.begin(21,22);
  Wire.setClock(400000);
  if (mpu.begin(0x68, &Wire) || mpu.begin(0x69, &Wire)) {
    mpu.setAccelerometerRange(MPU6050_RANGE_4_G);
    mpu.setGyroRange(MPU6050_RANGE_250_DEG);
    mpu.setFilterBandwidth(MPU6050_BAND_5_HZ);
    calibrateIMU();
  } else {
    Serial.println("IMU no detectada (0x68/0x69). Continuo sin IMU.");
  }

  //--- OLED: mensaje de inicio ------------------------------------------------
  oled.begin();
  oled.clearBuffer();
  oled.setFont(u8g2_font_6x10_tf);
  oled.drawStr(0, 12, "Sistema iniciado...");
  oled.sendBuffer();

  //--- Promedios móviles ------------------------------------------------------
  rainAvg.begin(); soilAvg.begin();

  //--- Timer de muestreo 20 Hz (ISR mínima -> flag) ---------------------------
  #ifndef ESP_ARDUINO_VERSION_MAJOR
    #define ESP_ARDUINO_VERSION_MAJOR 2
  #endif
  #if (ESP_ARDUINO_VERSION_MAJOR >= 3)
    sampleTimer = timerBegin(1000000);               // 1 MHz
    timerAttachInterrupt(sampleTimer, &onSampleTimer);
    timerAlarm(sampleTimer, 50000, true, 0);         // 50,000 us = 20 Hz
    timerStart(sampleTimer);
  #else
    sampleTimer = timerBegin(0, 80, true);           // 80 MHz/80 = 1 MHz
    timerAttachInterrupt(sampleTimer, &onSampleTimer, true);
    timerAlarmWrite(sampleTimer, 50000, true);       // 50,000 ticks
    timerAlarmEnable(sampleTimer);
  #endif

  //--- WiFi STA ---------------------------------------------------------------
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASS);

  //--- Rutas web --------------------------------------------------------------
  server.on("/",           HTTP_GET, handleRoot);
  server.on("/state.json", HTTP_GET, handleState);
  server.on("/silence",    HTTP_GET, handleSilence);
  server.begin();

  Serial.println("Listo: / (dashboard), /state.json (estado), /silence (silencio).");

  //====================== Timer MQTT (1 Hz) ======================//
  // (BLOQUE AÑADIDO) Timer HW independiente para agenda de publicación
  #ifndef ESP_ARDUINO_VERSION_MAJOR
    #define ESP_ARDUINO_VERSION_MAJOR 2
  #endif
  #if (ESP_ARDUINO_VERSION_MAJOR >= 3)
    mqttTimer = timerBegin(1000000);           // base 1 MHz
    timerAttachInterrupt(mqttTimer, &onMqttTimer);
    timerAlarm(mqttTimer, 1000000, true, 0);   // 1,000,000 us = 1 Hz
    timerStart(mqttTimer);
  #else
    mqttTimer = timerBegin(1, 80, true);       // usa otro timer HW (no el 0)
    timerAttachInterrupt(mqttTimer, &onMqttTimer, true);
    timerAlarmWrite(mqttTimer, 1000000, true); // 1 Hz
    timerAlarmEnable(mqttTimer);
  #endif

  mqttClient.setCallback(onMqttMsg);
  //====================== FIN Timer MQTT =========================//
}

//=============================================================================
// 6) LOOP: atender HTTP, muestrear sensores, calcular riesgos, actuar salidas,
//          emitir snapshot JSON y refrescar OLED
//=============================================================================

void loop(){
  // Atiende HTTP frecuentemente: baja latencia para /silence
  server.handleClient();

  //====================== MQTT keepalive =========================//
  // (BLOQUE AÑADIDO) Mantener conexión MQTT viva y no bloqueante
  ensureMqtt();
  //====================== FIN MQTT keepalive =====================//

  // Recalibración manual (opcional) por Serial
  if(Serial.available()){
    char ch=Serial.read();
    if(ch=='c'||ch=='C'){ calibrateIMU(); }
  }

  //--- Disparo de muestreo por flag de ISR -----------------------------------
  bool doSample=false; if(sampleFlag){ sampleFlag=false; doSample=true; }
  if(doSample){
    // ADC (rápido)
    rainRaw=analogRead(PIN_RAIN_AO);
    soilRaw=analogRead(PIN_SOIL_AO);
    rainAvgVal=rainAvg.reading(rainRaw);
    soilAvgVal=soilAvg.reading(soilRaw);

    // IMU
    static bool imuChecked=false, imuOkCached=false;
    if(!imuChecked){
      sensors_event_t a,g,t; imuOkCached = mpu.getEvent(&a,&g,&t);
      imuChecked=true;
    }
    if(imuOkCached){ mpu.getEvent(&lastA,&lastG,&lastT); }
    else{
      lastA.acceleration.x=0; lastA.acceleration.y=0; lastA.acceleration.z=9.80665f;
      lastG.gyro.x=lastG.gyro.y=lastG.gyro.z=0; lastT.temperature=25.0f;
    }
  }

  // Espera primera muestra válida
  static bool haveSample=false; if(doSample) haveSample=true; if(!haveSample){ yield(); return; }

  //--- Cálculo de roll/pitch relativos al baseline ---------------------------
  float rollAbs,pitchAbs; computeAngles(lastA,rollAbs,pitchAbs);
  float rollRel=rollAbs-ROLL_OFFS, pitchRel=pitchAbs-PITCH_OFFS;

  //--- Tasa robusta (EMA + ventana) ------------------------------------------
  unsigned long nowMs=millis();
  if(!emaInit){
    emaRoll=rollRel; emaPitch=pitchRel; emaInit=true;
    lastEmaMs=nowMs; lastRateWinTick=nowMs;
    lastEmaRoll=emaRoll; lastEmaPitch=emaPitch; g_tiltRateDegPerHour=0.0f;
  }else{
    float dt_ms=(float)(nowMs-lastEmaMs); if(dt_ms<0) dt_ms=0;
    float alpha=1.0f-expf(-dt_ms/EMA_TAU_MS); if(alpha<0)alpha=0; if(alpha>1)alpha=1;
    emaRoll += alpha*(rollRel-emaRoll); emaPitch += alpha*(pitchRel-emaPitch); lastEmaMs=nowMs;
    if(nowMs-lastRateWinTick>=RATE_WIN_MS){
      float dR=fabsf(emaRoll-lastEmaRoll), dP=fabsf(emaPitch-lastEmaPitch);
      float dAng = dR>dP?dR:dP; if(dAng<ANGLE_DEADBAND_DEG) dAng=0;
      float win_s=(nowMs-lastRateWinTick)/1000.0f; if(win_s<0.001f) win_s=0.001f;
      g_tiltRateDegPerHour=(dAng/win_s)*3600.0f;
      lastRateWinTick=nowMs; lastEmaRoll=emaRoll; lastEmaPitch=emaPitch;
    }
  }

  //--- Choque (desviación de 1g) ---------------------------------------------
  float amag = sqrtf(lastA.acceleration.x*lastA.acceleration.x +
                     lastA.acceleration.y*lastA.acceleration.y +
                     lastA.acceleration.z*lastA.acceleration.z);
  bool shock=(fabsf(amag-9.80665f) > (SHOCK_G_THRESH*9.80665f));

  //--- Lluvia (modo binario o intensidad %) ----------------------------------
  bool rainRisk=false; float rainPct=0.0f;
  if(RAIN_MODE_BINARY){
    bool rainWetNow=(rainAvgVal<RAIN_WET_ADC_THRESH); static unsigned long rainSince=0;
    if(rainWetNow){ if(!rainSince) rainSince=nowMs; } else rainSince=0;
    rainRisk=(rainSince && nowMs-rainSince>=RAIN_HOLD_MS); rainPct=rainWetNow?100.0f:0.0f;
  }else{
    rainPct=mapWetPercentFromADC((int)rainAvgVal, RAIN_ADC_DRY, RAIN_ADC_WET);
    const float RAIN_RISK_PERCENT=70.0f; static unsigned long rainHighSince=0;
    bool highNow=(rainPct>=RAIN_RISK_PERCENT);
    if(highNow){ if(!rainHighSince) rainHighSince=nowMs; } else rainHighSince=0;
    rainRisk=(rainHighSince && nowMs-rainHighSince>=RAIN_HOLD_MS);
  }

  //--- Suelo ------------------------------------------------------------------
  static unsigned long soilWetSinceLocal=0;
  bool soilWetNow=(SOIL_SENSOR_TYPE==CAPACITIVE)?(soilAvgVal<SOIL_WET_ADC_CAP):(soilAvgVal>SOIL_WET_ADC_RES);
  if(soilWetNow){ if(!soilWetSinceLocal) soilWetSinceLocal=nowMs; } else soilWetSinceLocal=0;
  bool soilRisk=(soilWetSinceLocal && nowMs-soilWetSinceLocal>=SOIL_HOLD_MS);

  //--- Vibración (ventanas) ---------------------------------------------------
  static unsigned long lastVibSnapshotMs=0, vibActiveSince=0; static uint32_t lastVibPulseSnapshot=0;
  if(nowMs-lastVibSnapshotMs>=VIB_WINDOW_MS){
    uint32_t pulses=vibPulses-lastVibPulseSnapshot; lastVibPulseSnapshot=vibPulses; lastVibSnapshotMs=nowMs;
    if(pulses>=VIB_PULSES_RISK) vibActiveSince=nowMs; cur_vibLastWin=pulses;
  }
  bool vibRisk=(vibActiveSince && nowMs-vibActiveSince<=VIB_HOLD_MS);

  //--- Riesgo total -> nivel de alerta crudo ---------------------------------
  bool tiltRisk = (fabsf(rollRel)>=TILT_ABS_DEG_THRESH) ||
                  (fabsf(pitchRel)>=TILT_ABS_DEG_THRESH) ||
                  (g_tiltRateDegPerHour>=TILT_RATE_DEG_PER_H) ||
                  shock;

  uint8_t riskCount=(rainRisk?1:0)+(soilRisk?1:0)+(vibRisk?1:0)+(tiltRisk?1:0);
  bool red=(riskCount>=3), yellow=(!red && riskCount==2), green=(!red && !yellow);
  uint8_t alert = red?2:(yellow?1:0);

  //--- Publicación de valores actuales (para /state.json) --------------------
  cur_rainRaw=rainRaw; cur_soilRaw=soilRaw; cur_rainPct=rainPct;
  cur_rollRel=rollRel; cur_pitchRel=pitchRel; cur_tiltRate=g_tiltRateDegPerHour;
  cur_shock=shock; cur_rainRisk=rainRisk; cur_soilRisk=soilRisk; cur_vibRisk=vibRisk; cur_tiltRisk=tiltRisk; cur_alert=alert;

  //--- Salidas físicas (respetan silencio) -----------------------------------
  bool silenced = wrapAfter(silenceUntil);
  if(silenced){
    // Solo VERDE y buzzer OFF durante la ventana
    digitalWrite(PIN_LED_RED,LOW); digitalWrite(PIN_LED_YELLOW,LOW); digitalWrite(PIN_LED_GREEN,HIGH);
    buzzerOn=false; BUZZER_OFF();
  }else{
    if(red){
      digitalWrite(PIN_LED_RED,HIGH); digitalWrite(PIN_LED_YELLOW,LOW); digitalWrite(PIN_LED_GREEN,LOW);
      if(millis()-lastBuzzToggle>=BUZZ_PERIOD_MS){
        lastBuzzToggle=millis(); buzzerOn=!buzzerOn;
        if(buzzerOn) BUZZER_ON(); else BUZZER_OFF();
      }
    }else if(yellow){
      digitalWrite(PIN_LED_RED,LOW); digitalWrite(PIN_LED_YELLOW,HIGH); digitalWrite(PIN_LED_GREEN,LOW);
      buzzerOn=false; BUZZER_OFF();
    }else{
      digitalWrite(PIN_LED_RED,LOW); digitalWrite(PIN_LED_YELLOW,LOW); digitalWrite(PIN_LED_GREEN,HIGH);
      buzzerOn=false; BUZZER_OFF();
    }
  }

  //--- Snapshot JSON ligero para /state.json (~5 Hz) -------------------------
  if(millis()-lastStateMs>=STATE_PERIOD_MS){
    lastStateMs=millis();
    unsigned long now=millis();
    unsigned long silLeft = silenced? (silenceUntil-now):0;
    uint8_t alertEff      = silenced? 0 : cur_alert;

    String j; j.reserve(180);
    j += F("{\"ts\":"); j += String(now); // se mantiene en JSON 
    j += F(",\"alertEff\":"); j += String(alertEff);
    j += F(",\"silenceLeft\":"); j += String(silLeft);
    j += F(",\"rainPct\":"); j += String(cur_rainPct,1);
    j += F(",\"rainRaw\":"); j += String(cur_rainRaw);
    j += F(",\"soilRaw\":"); j += String(cur_soilRaw);
    j += F(",\"rollRel\":"); j += String(cur_rollRel,2);
    j += F(",\"pitchRel\":"); j += String(cur_pitchRel,2);
    j += F(",\"tiltRate\":"); j += String(cur_tiltRate,2);
    j += F(",\"shock\":"); j += (cur_shock?"true":"false");
    j += F(",\"vibWin\":"); j += String((unsigned long)cur_vibLastWin);
    j += F(",\"rainRisk\":"); j += (cur_rainRisk?"true":"false");
    j += F(",\"soilRisk\":"); j += (cur_soilRisk?"true":"false");
    j += F(",\"vibRisk\":"); j += (cur_vibRisk?"true":"false");
    j += F(",\"tiltRisk\":"); j += (cur_tiltRisk?"true":"false");
    j += F("}");
    lastStateJson=j;
  }

  //====================== Publicación MQTT =======================//
  // Publica el último snapshot a 1 Hz cuando la ISR levantó flag
  if(mqttFlag){
    mqttFlag = false; // consumir la flag
    if(mqttClient.connected()){
      const char* payload = lastStateJson.length() ? lastStateJson.c_str() : "{}";
      mqttClient.publish(MQTT_TOPIC_STATE, payload);
    }
  }
  //====================== FIN Publicación MQTT ===================//

  //--- OLED (cadencia moderada) ----------------------------------------------
  static unsigned long lastOledMs=0;
  if(millis()-lastOledMs>=600){
    lastOledMs=millis();
    uint8_t alertEff = wrapAfter(silenceUntil)? 0 : cur_alert;
    drawOLED(alertEff, cur_rainPct, cur_soilRaw, cur_rollRel, cur_pitchRel, cur_tiltRate, cur_vibLastWin, cur_shock);
  }

  // Tiempo al servidor (ayuda a dar prioridad a /silence)
  server.handleClient();
  yield();
}


```

## Variables globales

```
# Ubidots (Industrial + TLS)
UBI_HOST=industrial.api.ubidots.com
UBI_PORT=8883
UBI_TOKEN=[...]
UBI_DEVICE=esp32_desliz
UBI_QOS=1

# Local
LOCAL_HOST=localhost
LOCAL_PORT=1883
LOCAL_USER=admin
LOCAL_PASS=admin
LOCAL_TOPIC=deslizamientos/state
LOCAL_QOS=1

# SQLite / envío
DB_PATH=/var/lib/ubibridge/ubibridge.db
BATCH_SIZE=1
SEND_INTERVAL=0.2

# OpenAI
OPENAI_API_KEY=[...]
OPENAI_MODEL=gpt-4o-mini
RECO_EVERY_SECONDS=15
RECO_MIN_ALERT=1

```

## Script de Python (documentado por IA)

```py
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
UbiBridge: Mosquitto (local) -> Ubidots (Industrial) con buffer SQLite,
           generación de recomendaciones (OpenAI) y control de silencio
           desde Ubidots hacia el ESP32.

Resumen de funciones:
- Escucha el estado del ESP32 en MQTT local (topic por defecto: deslizamientos/state).
- Guarda cada mensaje en SQLite (tabla readings).
- Publica a Ubidots (TLS) en /v1.6/devices/<device>.
- Cuando el nivel de alerta lo amerita, pide una recomendación al modelo de OpenAI
  y la publica a Ubidots en las variables:
    - rec_level (0/1/2)
    - recommendation (value=1 con context: {text, level, actions, actions_text})
- Escucha en Ubidots la variable 'silence' (último valor) y lo reenvía al MQTT local
  en 'deslizamientos/cmd/silence' para silenciar el ESP32.

"""

import json
import os
import re
import signal
import sqlite3
import ssl
import time
import threading

import paho.mqtt.client as mqtt
from openai import OpenAI


# =============================================================================
# CONFIG (variables de entorno)
# =============================================================================

# --- Broker MQTT local (entrada del ESP32) ---
LOCAL_HOST   = os.getenv("LOCAL_HOST", "localhost")
LOCAL_PORT   = int(os.getenv("LOCAL_PORT", "1883"))
LOCAL_USER   = os.getenv("LOCAL_USER", "admin")
LOCAL_PASS   = os.getenv("LOCAL_PASS", "admin")
LOCAL_TOPIC  = os.getenv("LOCAL_TOPIC", "deslizamientos/state")
LOCAL_QOS    = int(os.getenv("LOCAL_QOS", "1"))

# Topic de comando que entiende el ESP32 para silenciar (salida local)
LOCAL_SILENCE_TOPIC = "deslizamientos/cmd/silence"

# --- Ubidots MQTT (Industrial) ---
UBI_HOST     = os.getenv("UBI_HOST", "industrial.api.ubidots.com")
UBI_PORT     = int(os.getenv("UBI_PORT", "8883"))         # 8883 = TLS
UBI_TOKEN    = os.getenv("UBI_TOKEN", "")
UBI_DEVICE   = os.getenv("UBI_DEVICE", "esp32_desliz")
UBI_QOS      = int(os.getenv("UBI_QOS", "1"))
UBI_TOPIC    = f"/v1.6/devices/{UBI_DEVICE}"

# --- Rutas TLS ---
CAFILE       = os.getenv("CAFILE", "/etc/ssl/certs/ca-certificates.crt")

# --- SQLite ---
DB_PATH      = os.getenv("DB_PATH", "/var/lib/ubibridge/ubibridge.db")
BATCH_SIZE   = int(os.getenv("BATCH_SIZE", "1"))           # lecturas por lote
SEND_INTERVAL= float(os.getenv("SEND_INTERVAL", "0.2"))   # s

# --- OpenAI / Recomendaciones ---
OPENAI_API_KEY      = os.getenv("OPENAI_API_KEY", "")
OPENAI_MODEL        = os.getenv("OPENAI_MODEL", "gpt-4o-mini")
RECO_EVERY_SECONDS  = float(os.getenv("RECO_EVERY_SECONDS", "15"))
RECO_MIN_ALERT      = int(os.getenv("RECO_MIN_ALERT", "1"))  # 0/1/2

# Variables en Ubidots para recomendaciones
UBI_VAR_RECO_TEXT   = "recommendation"  # value=1 + context {text,level,actions,actions_text}
UBI_VAR_RECO_LEVEL  = "rec_level"       # 0/1/2


# =============================================================================
# Inicialización de SQLite
# =============================================================================

os.makedirs(os.path.dirname(DB_PATH), exist_ok=True)
conn = sqlite3.connect(DB_PATH, check_same_thread=False)
cur  = conn.cursor()
cur.execute("""
CREATE TABLE IF NOT EXISTS readings (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ts_ms INTEGER NOT NULL,
  payload TEXT NOT NULL,
  sent INTEGER NOT NULL DEFAULT 0
);""")
conn.commit()


# =============================================================================
# Estado global del puente
# =============================================================================

stop_event       = threading.Event()
ubi_connected    = False     # estado de conexión a Ubidots
last_reco_ts     = 0.0       # última vez que se pidió recomendación
last_sent_level  = None      # último nivel que se envió en recomendación

# Cliente OpenAI (si hay API Key)
oai = OpenAI(api_key=OPENAI_API_KEY) if OPENAI_API_KEY else None


# =============================================================================
# Utilidades: mapeo de JSON del ESP32 a payload Ubidots
# =============================================================================

def to_ubidots_payload(raw_json: str) -> str:
    """
    Convierte el JSON ligero del ESP32 (en /state.json) al formato Ubidots.
    No incluye timestamp (Ubidots usará el del servidor para “tiempo real”).
    """
    j = json.loads(raw_json)
    out = {}
    mapping = {
        "alertEff":"alert",
        "rainPct":"rain_pct",
        "rainRaw":"rain_raw",
        "soilRaw":"soil_raw",
        "rollRel":"roll_deg",
        "pitchRel":"pitch_deg",
        "tiltRate":"tilt_rate_dph",
        "shock":"shock",
        "vibWin":"vib_count",
        "rainRisk":"rain_risk",
        "soilRisk":"soil_risk",
        "vibRisk":"vib_risk",
        "tiltRisk":"tilt_risk"
    }
    for k, lbl in mapping.items():
        if k in j:
            val = j[k]
            if isinstance(val, bool):
                val = 1 if val else 0
            out[lbl] = {"value": val}
    # Echo del estado como contexto (útil para debug en Ubidots)
    out["state"] = {"value": 1, "context": j}
    return json.dumps(out)


# =============================================================================
# MQTT Ubidots (salida + escucha de 'silence')
#   - API v2 de callbacks para evitar warnings deprecados
# =============================================================================

def on_ubi_connect(client, userdata, flags, reason_code, properties):
    """Conexión a Ubidots (TLS)."""
    global ubi_connected
    ubi_connected = (int(reason_code) == 0)
    print("[ubi] conectado" if ubi_connected else f"[ubi] rc={int(reason_code)}")
    if ubi_connected:
        # Suscríbete al último valor (lv) de la variable 'silence'
        client.subscribe(f"/v1.6/devices/{UBI_DEVICE}/silence/lv", qos=1)

def on_ubi_disconnect(client, userdata, reason_code, properties):
    """Desconexión de Ubidots."""
    global ubi_connected
    ubi_connected = False
    print(f"[ubi] desconectado rc={int(reason_code)}")

def on_ubi_message(client, userdata, msg):
    """
    Reacción a cambios en la variable 'silence' en Ubidots:
    reenvía el valor al broker local (topic que escucha el ESP32).
    """
    try:
        if msg.topic.endswith("/silence/lv"):
            val = msg.payload.decode().strip()
            # Reenvío “tal cual” (texto: "10", "30", etc.)
            local.publish(LOCAL_SILENCE_TOPIC, val, qos=1, retain=False)
            print(f"[ubi->local] silence {val}")
    except Exception as e:
        print(f"[ubi->local] cmd error: {e}")

ubi = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, client_id="ubibridge-ubi")
ubi.username_pw_set(UBI_TOKEN, "")
if UBI_PORT == 8883:
    ubi.tls_set(ca_certs=CAFILE, certfile=None, keyfile=None,
                cert_reqs=ssl.CERT_REQUIRED, tls_version=ssl.PROTOCOL_TLS_CLIENT)
    ubi.tls_insecure_set(False)
ubi.on_connect    = on_ubi_connect
ubi.on_disconnect = on_ubi_disconnect
ubi.on_message    = on_ubi_message


# =============================================================================
# MQTT Local (entrada del ESP32)
# =============================================================================

def try_publish_immediate(raw: str) -> bool:
    """Intenta publicar a Ubidots inmediatamente si está conectado."""
    if not ubi_connected:
        return False
    payload = to_ubidots_payload(raw)
    res = ubi.publish(UBI_TOPIC, payload, qos=UBI_QOS, retain=False)
    return res.rc == mqtt.MQTT_ERR_SUCCESS

def on_local_connect(client, userdata, flags, reason_code, properties):
    """Conexión al broker local."""
    if int(reason_code) == 0:
        print("[local] conectado")
        client.subscribe(LOCAL_TOPIC, LOCAL_QOS)
    else:
        print(f"[local] rc={int(reason_code)}")

def on_local_message(client, userdata, msg):
    """
    Mensaje del ESP32:
    - Guarda en SQLite.
    - Publica a Ubidots (intento inmediato).
    - Dispara recomendación si corresponde.
    """
    global last_reco_ts, last_sent_level
    try:
        raw = msg.payload.decode("utf-8")
        j = json.loads(raw)
        ts = int(j.get("ts", int(time.time() * 1000)))

        cur.execute("INSERT INTO readings (ts_ms, payload, sent) VALUES (?,?,0)", (ts, raw))
        rowid = cur.lastrowid
        conn.commit()

        # Intento inmediato
        if try_publish_immediate(raw):
            cur.execute("UPDATE readings SET sent=1 WHERE id=?", (rowid,))
            conn.commit()

        # Recomendaciones (debounce + nivel mínimo)
        try:
            cur_alert = int(j.get("alertEff", j.get("alert", 0)))
            now = time.time()
            should = (cur_alert >= RECO_MIN_ALERT) and ((now - last_reco_ts) >= RECO_EVERY_SECONDS)
            if last_sent_level is None or cur_alert > last_sent_level:
                should = True
            if should:
                rec = fetch_recommendation_from_gpt(j)
                if rec:
                    publish_recommendation_to_ubidots(rec)
                    last_reco_ts = now
                    last_sent_level = cur_alert
        except Exception as e:
            print(f"[reco] error trigger: {e}")

    except Exception as e:
        print(f"[local] error al procesar mensaje: {e}")

local = mqtt.Client(mqtt.CallbackAPIVersion.VERSION2, client_id="ubibridge-local")
if LOCAL_USER or LOCAL_PASS:
    local.username_pw_set(LOCAL_USER, LOCAL_PASS)
local.on_connect = on_local_connect
local.on_message = on_local_message


# =============================================================================
# Sender (de SQLite a Ubidots en segundo plano)
# =============================================================================

def sender_loop():
    """Toma lecturas pendientes (sent=0) y las sube a Ubidots por lotes."""
    while not stop_event.is_set():
        try:
            if not ubi_connected:
                time.sleep(0.5)
                continue

            cur.execute("SELECT id, payload FROM readings WHERE sent=0 ORDER BY id ASC LIMIT ?", (BATCH_SIZE,))
            rows = cur.fetchall()
            if not rows:
                time.sleep(SEND_INTERVAL)
                continue

            for _id, raw in rows:
                payload = to_ubidots_payload(raw)
                res = ubi.publish(UBI_TOPIC, payload, qos=UBI_QOS, retain=False)
                if res.rc == mqtt.MQTT_ERR_SUCCESS:
                    cur.execute("UPDATE readings SET sent=1 WHERE id=?", (_id,))
                    conn.commit()
                else:
                    print(f"[ubi] fallo publish id={_id} rc={res.rc}")
                    time.sleep(0.5)
                    break

        except Exception as e:
            print(f"[ubi] sender error: {e}")
            time.sleep(1.0)


# =============================================================================
# Recomendaciones (OpenAI)
# =============================================================================

def build_recommendation_prompt(state: dict) -> str:
    """
    Genera un prompt compacto para obtener una recomendación operativa.
    Respuesta requerida SOLO en JSON (level/text/actions).
    """
    alert    = state.get("alertEff", state.get("alert", 0))
    rainpct  = state.get("rainPct", 0)
    soilraw  = state.get("soilRaw", 0)
    tilt_dph = state.get("tiltRate", 0)
    vib      = state.get("vibWin", 0)
    shock    = state.get("shock", False)
    risks    = {
        "lluvia": bool(state.get("rainRisk", False)),
        "suelo":  bool(state.get("soilRisk", False)),
        "vibra":  bool(state.get("vibRisk", False)),
        "inclin": bool(state.get("tiltRisk", False)),
    }
    text = f"""Eres un sistema de soporte operacional para deslizamientos.
Habla en español, claro y conciso.

Datos:
- Alerta: {alert}
- Lluvia: {float(rainpct):.1f}%
- Suelo ADC: {soilraw}
- Tasa inclinación: {float(tilt_dph):.2f} °/h
- Vibración: {vib}
- Choque: {"sí" if shock else "no"}
- Riesgos: {", ".join([k for k,v in risks.items() if v]) or "ninguno"}

Responde SOLO JSON (máx 300 chars en "text"):
{{
  "level": 0|1|2,
  "text": "recomendación corta",
  "actions": ["acción 1", "acción 2", "acción 3"]
}}
"""
    return text

def fetch_recommendation_from_gpt(state: dict) -> dict | None:
    """Llama a OpenAI y devuelve un dict con level/text/actions o None."""
    if not oai:
        return None
    prompt = build_recommendation_prompt(state)
    try:
        resp = oai.chat.completions.create(
            model=OPENAI_MODEL,
            messages=[
                {"role": "system", "content": "Eres un asistente experto en gestión del riesgo por deslizamientos."},
                {"role": "user", "content": prompt},
            ],
            temperature=0.2,
            max_tokens=300,
        )
        content = resp.choices[0].message.content
        try:
            rec = json.loads(content)
        except Exception:
            m = re.search(r"\{.*\}", content, re.S)
            rec = json.loads(m.group(0)) if m else None
        if not rec or "text" not in rec:
            return None
        level = max(0, min(2, int(rec.get("level", 0)))))
        text  = str(rec.get("text", "")).strip()
        actions = rec.get("actions", [])
        if not isinstance(actions, list):
            actions = []
        return {"level": level, "text": text, "actions": actions}
    except Exception as e:
        print(f"[reco] error OpenAI SDK: {e}")
        return None

def publish_recommendation_to_ubidots(rec: dict):
    """Publica rec_level y recommendation (con context) a Ubidots."""
    if not rec:
        return
    actions = rec.get("actions", [])
    if not isinstance(actions, list):
        actions = []
    ctx = {
        "text": rec.get("text", ""),
        "level": int(rec.get("level", 0)),
        "actions": actions,
        "actions_text": " • ".join(actions)[:240]  # útil para mostrar en una tabla
    }
    payload = json.dumps({
        UBI_VAR_RECO_LEVEL: {"value": int(rec["level"])},
        UBI_VAR_RECO_TEXT:  {"value": 1, "context": ctx},
    })
    res = ubi.publish(UBI_TOPIC, payload, qos=UBI_QOS, retain=False)
    if res.rc != mqtt.MQTT_ERR_SUCCESS:
        print(f"[ubi] fallo publish reco rc={res.rc}")


# =============================================================================
# Señales / Main
# =============================================================================

def handle_sig(signum, frame):
    """Apagado limpio."""
    stop_event.set()
    try:
        local.disconnect()
    except Exception:
        pass
    try:
        ubi.disconnect()
    except Exception:
        pass

def main():
    # Señales
    signal.signal(signal.SIGTERM, handle_sig)
    signal.signal(signal.SIGINT,  handle_sig)

    # Conexiones no bloqueantes
    local.connect_async(LOCAL_HOST, LOCAL_PORT, keepalive=30)
    ubi.connect_async(UBI_HOST, UBI_PORT, keepalive=30)

    local.loop_start()
    ubi.loop_start()

    # Hilo de envío (DB -> Ubidots)
    t = threading.Thread(target=sender_loop, daemon=True)
    t.start()

    # Bucle principal liviano
    while not stop_event.is_set():
        time.sleep(0.5)

    # Cierre
    t.join(timeout=2.0)
    local.loop_stop()
    ubi.loop_stop()
    conn.close()


if __name__ == "__main__":
    main()


## HTML para recomendaciones con IA en Ubidots (documentado con IA)
```html

<div id="card">
  <div class="row">
    <!-- “semáforo” que cambia de color según el nivel -->
    <div id="light" class="light"></div>

    <!-- bloque de título + etiqueta de nivel -->
    <div>
      <div class="title">Nivel de actuación</div>
      <div id="levelLabel" class="level">—</div>
    </div>
  </div>

  <!-- recomendación principal -->
  <div class="title mt">Recomendación</div>
  <div id="recoText" class="reco">—</div>

  <!-- hasta 5 acciones sugeridas -->
  <div class="title mt">Acciones</div>
  <ul id="actions" class="actions"></ul>

  <!-- timestamp de la última actualización -->
  <div id="ts" class="ts">—</div>
</div>

<style>
  /* Contenedor principal (tema oscuro) */
  #card{font-family:system-ui,Segoe UI,Roboto,Arial;padding:14px;background:#12161a;color:#e7eef5;border:1px solid #1d242c;border-radius:14px}
  .row{display:flex;align-items:center;gap:12px}

  /* Luz de estado (se colorea por JS) */
  .light{width:22px;height:22px;border-radius:50%;box-shadow:0 0 16px rgba(0,0,0,.25)}

  /* Jerarquía tipográfica */
  .title{font-size:12px;color:#9fb1c4;text-transform:uppercase;letter-spacing:.04em}
  .level{font-size:20px;font-weight:800;margin-top:2px}
  .reco{font-size:14px;margin-top:4px}

  /* Lista de acciones sin padding extra */
  .actions{margin:6px 0 0 18px;padding:0}
  .actions li{margin:2px 0}

  /* Utilidades */
  .mt{margin-top:10px}
  .ts{margin-top:10px;color:#8aa0b5;font-size:11px}
</style>

<script>
/* ============================
   Configuración de API
   ============================ */
const TOKEN   = 'BBUS-9fmfDSf4QT52CwenZUztw9TOxqloEQ'; // ⚠️ Token sensible; evita exponerlo en producción.
const DEVICE  = 'cundinamarca01';
const VAR_LEVEL = 'rec_level';
const VAR_RECO  = 'recommendation';
const HOST    = 'https://industrial.api.ubidots.com'; // Si usas STEM, cambiar a: https://things.ubidots.com
const HEADERS = {'X-Auth-Token': TOKEN, 'Content-Type':'application/json'};

/* Referencias a nodos del DOM */
const lightEl   = document.getElementById('light');
const levelEl   = document.getElementById('levelLabel');
const textEl    = document.getElementById('recoText');
const actionsEl = document.getElementById('actions');
const tsEl      = document.getElementById('ts');

/* Mapea el valor numérico de nivel a etiqueta/color */
function fmtLevel(n){
  if(n===2) return {label:'Acción inmediata',  color:'#ff5d57'};
  if(n===1) return {label:'Alerta preventiva', color:'#f9c846'};
  return      {label:'Monitorear',            color:'#18b26b'};
}

/* Pide el último valor de una variable de dispositivo */
async function getLast(device, variable){
  const url = `${HOST}/api/v1.6/devices/${encodeURIComponent(device)}/${encodeURIComponent(variable)}/values?page_size=1`;
  const r = await fetch(url,{headers:HEADERS});
  if(!r.ok) throw new Error(await r.text());
  const j = await r.json();
  return j.results && j.results[0] ? j.results[0] : null;
}

/* Formatea timestamp a locale del navegador (ej. es-CO) */
function fmtTS(ms){
  try{
    return new Date(ms).toLocaleString();
  }catch{ return ''; }
}

/* Lógica principal: lee datos y refresca UI */
async function refresh(){
  try{
    // Pedimos ambas variables en paralelo
    const [lv, rc] = await Promise.all([
      getLast(DEVICE, VAR_LEVEL),
      getLast(DEVICE, VAR_RECO)
    ]);

    /* --- Nivel --- */
    const level = (lv && typeof lv.value === 'number') ? (lv.value|0) : 0; // force entero
    const L = fmtLevel(level);
    lightEl.style.background = L.color;
    lightEl.style.boxShadow  = `0 0 16px ${L.color}88`; // halo del mismo color
    levelEl.textContent = `${level} · ${L.label}`;

    /* --- Recomendación y acciones --- */
    const ctx = (rc && rc.context) ? rc.context : {};
    const txt = ctx.text || '—';
    textEl.textContent = txt;

    // Admite array context.actions o string context.actions_text separado por " • "
    const acts = Array.isArray(ctx.actions)
      ? ctx.actions
      : (ctx.actions_text ? String(ctx.actions_text).split(' • ') : []);

    actionsEl.innerHTML = '';
    (acts.slice(0,5)).forEach(a=>{
      const li = document.createElement('li');
      li.textContent = a; // textContent evita inyección de HTML
      actionsEl.appendChild(li);
    });

    /* --- Timestamp --- */
    const ts = (rc && rc.timestamp) ? rc.timestamp :
               (lv && lv.timestamp) ? lv.timestamp : null;
    tsEl.textContent = ts ? `Última actualización: ${fmtTS(ts)}` : '';
  }catch(e){
    // Falla de red/API o sin datos
    textEl.textContent = 'Sin datos / error de API';
    console.error(e);
  }
}

/* Primer render inmediato y polling cada 5s */
refresh();
setInterval(refresh, 5000);
</script>


```



## Diagrama de bloques

<img width="1303" height="1780" alt="digrama de bloques" src="https://github.com/user-attachments/assets/4313671b-03e2-4106-b8e1-111bec69d5c9" />

## Esquemáticos de interconexión

<img width="1150" height="600" alt="DiagramaConexion" src="https://github.com/user-attachments/assets/78c5a347-5995-4f74-9747-42f59156ad03" />

---

# Referencias
[1] MQTT, “MQTT - The Standard for IoT Messaging,” mqtt.org, 2024. https://mqtt.org/
‌‌
‌[2] S. Hao, W. Hao, J. Fu, F. Jiang, y Q. Zhang, “Landslide Monitoring and Early Warning System based on Edge Computing,” IOP Conf. Ser.: Earth Environ. Sci., vol. 861, no. 4, Art. no. 042056, 2021, doi: 10.1088/1755-1315/861/4/042056.

[3] S. Bagwari, A. Gehlot, R. Singh, N. Priyadarshi, and B. Khan, “Low-Cost Sensor-Based and LoRaWAN Opportunities for Landslide Monitoring Systems on IoT Platform: A Review,” IEEE Access, vol. 10, pp. 7107–7127, 2022, doi: https://doi.org/10.1109/access.2021.3137841.

[4] “Guide for Rain Sensor FC-37 or YL-83 with Arduino | Random Nerd Tutorials,” Jul. 14, 2016. https://randomnerdtutorials.com/guide-for-rain-sensor-fc-37-or-yl-83-with-arduino/

[5] “Tutorial MPU6050, Acelerómetro y Giroscopio,” Naylamp Mechatronics - Perú. https://naylampmechatronics.com/blog/45_tutorial-mpu6050-acelerometro-y-giroscopio.html

[6] Play with Circuit, “Interfacing Soil Moisture Sensor With Arduino,” Medium, Jul. 24, 2024. https://medium.com/@playwithcircuit/interfacing-soil-moisture-sensor-with-arduino-be0e491b1a05 (accessed Sep. 22, 2025).

[7] “Lección 24: Módulo Sensor de Vibración (SW-420) — documentación de SunFounder Universal Maker Sensor Kit -,” Sunfounder.com, 2025. https://docs.sunfounder.com/projects/umsk/es/latest/03_esp32/esp32_lesson24_vibration_sensor.html#esp32-lesson24-vibration-sensor (accessed Sep. 22, 2025).

[8] JChristensen, “GitHub - JChristensen/movingAvg: A simple Arduino library for calculating moving averages.,” GitHub, Nov. 04, 2024. https://github.com/JChristensen/movingAvg

[9] “ESP32 Useful Wi-Fi Library Functions (Arduino IDE) | Random Nerd Tutorials,” Feb. 12, 2021. https://randomnerdtutorials.com/esp32-useful-wi-fi-functions-arduino/

[10] L. Llamas, “What are and how to use interrupts in Arduino,” Luis Llamas, Apr. 28, 2016. https://www.luisllamas.es/en/what-are-how-use-arduino-interrupts/ (accessed Sep. 23, 2025).
‌
[11] M. Fukuhara, T. Uchimura, L. Wang, S. Tao, and J. Tang, “Study on the Prediction of Slope Failure and Early Warning Thresholds Based on Model Tests,” Geotechnics, vol. 4, no. 1, pp. 1–17, Dec. 2023, doi: https://doi.org/10.3390/geotechnics4010001.

[12] “AbortController - Web APIs | MDN,” Mozilla.org, Sep. 17, 2025. https://developer.mozilla.org/en-US/docs/Web/API/AbortController (accessed Sep. 29, 2025).

[13] “How to Create Sparkline Charts with JS,” AnyChart News, Jan. 13, 2022. https://www.anychart.com/blog/2022/01/13/sparklines-javascript/ (accessed Sep. 29, 2025).

[14] Espressif Systems, “WiFi library (WiFi.h) — Arduino core for the ESP32,” GitHub repository. Disponible en: <https://github.com/espressif/arduino-esp32/blob/master/libraries/WiFi/src/WiFi.h>. Accedido: 29 Sep. 2025.

[15] Espressif Systems, “WebServer library (WebServer.h) — Arduino core for the ESP32,” GitHub repository. Disponible en: <https://github.com/espressif/arduino-esp32/blob/master/libraries/WebServer/src/WebServer.h>. Accedido: 29 Sep. 2025.

[16] Arduino, “Wire library (I2C),” documentación oficial. Disponible en: <https://www.arduino.cc/en/Reference/wire>. Accedido: 29 Sep. 2025.

[17] O. Kraus, “U8g2 — Universal Graphics Library for Monochrome Displays,” GitHub repository. Disponible en: <https://github.com/olikraus/u8g2>. Accedido: 29 Sep. 2025.

[18] Adafruit Industries, “Adafruit MPU6050 — Arduino library,” documentación y repositorio. Disponible en: <https://docs.arduino.cc/libraries/adafruit-mpu6050> y <https://github.com/adafruit/Adafruit_MPU6050>. Accedido: 29 Sep. 2025.

[19] Espressif Systems, “Analog to Digital Converter (ADC) — ESP32 API Reference (esp_adc_cal),” documentación oficial ESP-IDF. Disponible en: <https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/adc.html>. Accedido: 29 Sep. 2025.

[20] Espressif Systems, “UART — ESP-IDF API Reference,” disponible en: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/uart.html. Accedido: 29 Sep. 2025.

‌[21] Espressif Systems, “Wi-Fi — ESP-IDF Programming Guide (Station/AP/NAN),” disponible en: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/network/esp_wifi.html. Accedido: 29 Sep. 2025.

[22] Espressif Systems, “WebServer library (WebServer.h) — Arduino core for the ESP32,” disponible en: https://github.com/espressif/arduino-esp32/blob/master/libraries/WebServer/src/WebServer.h. Accedido: 29 Sep. 2025.

[23] Espressif Systems, “I2C — Arduino-ESP32 API (pins por defecto y setPins),” disponible en: https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html. Accedido: 29 Sep. 2025.

[24] O. Kraus, “u8g2reference — U8g2 (constructores HW/SW I2C y cableado),” disponible en: https://github.com/olikraus/u8g2/wiki/u8g2reference. Accedido: 29 Sep. 2025.

[25] Espressif Systems, “GPIO — Arduino-ESP32 (attachInterrupt y modos de interrupción),” disponible en: https://docs.espressif.com/projects/arduino-esp32/en/latest/api/gpio.html. Accedido: 29 Sep. 2025.

[26] Espressif Systems, “Timer — Arduino-ESP32 (timerBegin, timerAttachInterrupt, alarm),” disponible en: https://espressif-docs.readthedocs-hosted.com/projects/arduino-esp32/en/latest/api/timer.html. Accedido: 29 Sep. 2025.

[27] Espressif Systems, “Analog to Digital Converter (ADC) — ESP32 (canales ADC1, resolución y calibración),” disponible en: https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/peripherals/adc.html. Accedido: 29 Sep. 2025.

‌[28] Arduino.cc, 2025. https://docs.arduino.cc/libraries/pubsubclient/. Accedido: 30 Oct. 2025.

[29] Eclipse Foundation, “Eclipse Mosquitto,” Eclipse Mosquitto, Jan. 08, 2018. https://mosquitto.org/. Accedido: 4 Nov. 2025.
‌
[30] T. H. Team, “Quality of Service 0,1 & 2 - MQTT Essentials: Part 6,” www.hivemq.com, Feb. 16, 2015. https://www.hivemq.com/blog/mqtt-essentials-part-6-mqtt-quality-of-service-levels/. Accedido: 4 Nov. 2025.
‌
[31] Python Software Foundation, “json — JSON encoder and decoder,” Python Documentation. [Python documentation](https://docs.python.org/3/library/json.html?utm_source=chatgpt.com)

[32] Python Software Foundation, “os — Miscellaneous operating system interfaces,” Python Documentation. [Python documentation](https://docs.python.org/3/library/os.html?utm_source=chatgpt.com)

[33] Python Software Foundation, “re — Regular expression operations,” Python Documentation.[Python documentation](https://docs.python.org/3/library/re.html?utm_source=chatgpt.com)

[34] Python Software Foundation, “signal — Set handlers for asynchronous events,” Python Documentation. [Python documentation](https://docs.python.org/3/library/signal.html?utm_source=chatgpt.com)

[35] Python Software Foundation, “sqlite3 — DB-API 2.0 interface for SQLite databases,” Python Documentation. [Python documentation](https://docs.python.org/3/library/sqlite3.html?utm_source=chatgpt.com)

[36] Python Software Foundation, “ssl — TLS/SSL wrapper for socket objects,” Python Documentation. [Python documentation](https://docs.python.org/3/library/ssl.html?utm_source=chatgpt.com)

[37] Python Software Foundation, “time — Time access and conversions,” Python Documentation. [Python documentation](https://docs.python.org/3/library/time.html?utm_source=chatgpt.com)

[38] Python Software Foundation, “threading — Thread-based parallelism,” Python Documentation. [Python documentation](https://docs.python.org/3/library/threading.html?utm_source=chatgpt.com)

[39] Eclipse Foundation, “client module — Eclipse Paho MQTT (Python),” Eclipse Paho Documentation. [eclipse.dev](https://eclipse.dev/paho/files/paho.mqtt.python/html/client.html?utm_source=chatgpt.com)

[40] OpenAI, “OpenAI Python SDK — API Reference,” OpenAI Platform Docs.