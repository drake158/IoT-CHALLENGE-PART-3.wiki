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

Finalmente, esta iteración añade un gateway IoT basado en Raspberry Pi para almacenamiento y procesamiento local y además como broker MQTT. Se seleccionó Mosquitto [29] y QoS 1 [30] para equilibrar velocidad con confiabilidad en el envío/recepción (aunque no todo dato es crítico, ciertas alertas requieren entrega garantizada). La plataforma IoT que expone los datos y actúa como suscriptor en la arquitectura MQTT es Ubidots, elegida por su facilidad de integración. Como paso final, un módulo de IA analizará la telemetría y generará recomendaciones para la toma de decisiones de las autoridades.

### Diagrama de Bloques

<img width="663" height="1552" alt="Diagrama de bloques" src="https://github.com/user-attachments/assets/7039fd03-b654-48e4-86b1-7705a0436e5a" />

### UML propuesto

![Derrumbes UML](https://github.com/user-attachments/assets/658b76ed-9040-4d13-a5f1-21f76b849682)

### Esquemáticos de interconexión

<img width="1350" height="850" alt="Diagrama de conexion" src="https://github.com/user-attachments/assets/bcacb734-1f38-4bfe-955c-479742dafdf7" />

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

#### Módulo de almacenamiento de datos
s

#### Módulo de procesamiento de datos
s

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
El dispositivo IoT se conecta a un punto de acceso inalámbrico creado desde un teléfono celular, lo que permite establecer la comunicación sin necesidad de una red fija o infraestructura adicional. Una vez dentro de esta red, cualquier dispositivo conectado podrá acceder a la página web alojada en la dirección IP 172.20.10.10, la cual actúa como interfaz principal del sistema. En esta página se recopilan los datos enviados por el dispositivo y se presentan de manera clara y dinámica a través de gráficas interactivas, lo que facilita su interpretación y análisis en tiempo real.

La transmisión de la información se realiza mediante el formato de texto JSON. Gracias a este formato, los datos pueden ser procesados eficientemente por la página web, transformándose en representaciones gráficas que proporcionan al usuario una visión inmediata del comportamiento y estado de las variables monitoreadas. En conjunto, este esquema de conexión y visualización convierte al sistema en una solución práctica y accesible para la recolección, gestión y análisis de información en entornos de red local.

## Análisis de resultados

El sistema IoT cumplió con los objetivos principales de conectividad y visualización. La ESP32 alojó un servidor web en la IP 172.20.10.10, accesible desde cualquier dispositivo conectado al punto de acceso del celular. Esto permitió consultar en tiempo real los datos enviados en formato JSON y graficarlos dinámicamente en un dashboard sencillo, garantizando una interpretación clara de las variables medidas.

En las pruebas, los sensores respondieron de manera coherente a los estímulos simulados en la maqueta, activando alarmas y actualizando el tablero en tiempo real. Esto confirmó la pertinencia de la lógica de umbrales y la capacidad del sistema para detectar condiciones de riesgo con buena precisión, aunque el uso de sensores económicos generó cierto nivel de ruido y la conectividad dependió de la estabilidad del punto de acceso móvil.

Entre las limitaciones más relevantes se identificó la necesidad de optimizar el software para evitar fragmentación de código, así como mejorar el cableado interno del prototipo para aumentar confiabilidad y mantenimiento. Aun con estas dificultades, el dispositivo demostró ser una solución funcional y escalable, que puede evolucionar con sensores de mayor precisión e infraestructura de red más robusta.

---

# Retos presentados
Al momento de programar la depuración del código se presentó mucho "código espagueti" donde programabamos y una vez funcional un código cambiado no se eliminaban los módulos editados, causando caos en el código. Además al reducir el tamaño del dispositivo se complicó el orden de los cables, un aspecto a mejorar en el dispositivo. La cuestión de falsos positivos fue importante durante la experimentación pero se pudo corregir mediante múltiples pruebas.Otro de los retos que se presentaron fue la optimización de datos, es decir, el poder activar el silenciado y transmitir los datos captados de forma eficiente. 

---

# Conclusiones
La solución con servidor embebido en la ESP32 cumplió el objetivo de ofrecer conectividad local y visualización en tiempo casi real sin depender de la nube, lo que favorece la resiliencia en entornos con conectividad limitada. La fusión de señales con umbrales y periodos de persistencia, junto con promedios móviles y ventanas para vibración, redujo falsos positivos y permitió alertas coherentes en las pruebas. La estimación de orientación y tasa de cambio con la IMU amplió la detección a movimientos lentos y choques, mientras que la doble notificación en sitio y en el dashboard mejoró la consciencia situacional. Persisten límites derivados de sensores económicos y recursos de la ESP32, así como la dependencia de la WLAN para acceso concurrente, pero el diseño demostró ser funcional, escalable y alineado con criterios básicos de seguridad, usabilidad y compatibilidad. Se identificaron mejoras necesarias en ordenamiento del cableado y refactorización del software para elevar mantenibilidad y confiabilidad, dejando una base reproducible para evolucionar hacia sensores de mayor precisión y despliegues de campo.

---

# Anexos
## Código fuente

```
```

## UML

![Derrumbes UML](https://github.com/user-attachments/assets/658b76ed-9040-4d13-a5f1-21f76b849682)

## Diagrama de bloques

<img width="663" height="1552" alt="Diagrama de bloques" src="https://github.com/user-attachments/assets/7039fd03-b654-48e4-86b1-7705a0436e5a" />

## Esquemáticos de interconexión

<img width="1350" height="850" alt="Diagrama de conexion" src="https://github.com/user-attachments/assets/bcacb734-1f38-4bfe-955c-479742dafdf7" />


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

