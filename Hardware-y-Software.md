# Materiales y componentes

Para desarrollar el prototipo del **Sistema IoT para la Detección de Incendios en el Interior de una Vivienda**, se utilizarán diferentes componentes electrónicos destinados a la adquisición de variables ambientales, procesamiento de información, generación de alertas y ejecución de acciones de respuesta.

El sistema integra sensores de **temperatura, humedad, presión, calidad del aire, humo, gases y presencia de flama**, además de un módulo GPS para obtener la ubicación geográfica del dispositivo. La información será procesada por un **ESP32**, que determinará el nivel de riesgo y controlará los diferentes actuadores.

Como mecanismos de respuesta se utilizarán **LED, buzzer, pantalla OLED, servomotores y una bomba de agua conectada a un sistema de aspersión**, permitiendo representar diferentes acciones ante una posible situación de incendio.

> **Nota:** El prototipo tiene fines académicos y demostrativos. Los sensores utilizados no sustituyen detectores de humo, gas o sistemas contra incendios certificados para una vivienda real.

---

## Componentes principales

| Cantidad | Componente | Modelo | Función |
|---:|---|---|---|
| 1 | Microcontrolador | ESP32 DevKit V1 | Adquirir y procesar las lecturas de los sensores, evaluar el nivel de riesgo, controlar actuadores y establecer comunicación mediante Wi-Fi. |
| 1 | Sensor ambiental | BME680 | Medir temperatura, humedad, presión y cambios relacionados con la calidad del aire. |
| 1 | Sensor de humo y gases | MQ-2 | Detectar cambios asociados con humo y determinados gases combustibles o inflamables. |
| 1 | Sensor de flama | KY-026 | Detectar radiación infrarroja asociada con la presencia de una llama. |
| 1 | Módulo GPS | NEO-6M | Obtener las coordenadas geográficas del dispositivo. |
| 1 | Pantalla | OLED 0.96" I2C | Mostrar localmente las mediciones, estado del sistema y nivel de riesgo. |
| 1 | Buzzer | Buzzer activo | Generar una alarma sonora ante condiciones de riesgo. |
| 3 | Indicadores LED | Verde, amarillo y rojo | Representar visualmente los diferentes niveles de riesgo. |
| 1 | Pulsador | Push button | Permitir realizar pruebas y silenciar o restablecer la alarma según la lógica implementada. |
| 1 | Bomba de agua | Bomba DC de 5 V | Impulsar agua hacia el sistema de aspersión como mecanismo demostrativo de respuesta. |
| 1 | Sistema de aspersión | Microaspersor / boquilla nebulizadora | Distribuir el agua proporcionada por la bomba. |
| 2 | Servomotor | Servo compatible con ESP32 | Representar la apertura o cierre de puertas dentro del prototipo. |
| Varios | Resistencias | 220 Ω | Limitar la corriente de los LED y protegerlos. |
| 1 | Protoboard | Tamaño mediano | Facilitar el montaje temporal de los componentes electrónicos. |
| Varios | Cables | Jumper M-M, M-H y H-H | Realizar las conexiones eléctricas entre sensores, actuadores y ESP32. |
| 1 | Cable USB | Compatible con ESP32 | Programar y alimentar el microcontrolador. |
| 1 | Fuente de alimentación | 5 V | Proporcionar alimentación a los componentes que lo requieran. |
| 1 | Depósito | Recipiente para agua | Almacenar el agua utilizada por la bomba durante la demostración. |
| 1 | Vivienda a escala | Prototipo físico | Representar el espacio interior de una vivienda para realizar las pruebas del sistema. |

---

# Descripción de los componentes

## ESP32 DevKit V1

### ¿Qué es?

El NodeMCU ESP32, de la misma familia que el ESP8266, es un dispositivo muy útil para proyectos de IoT, debido a su capacidad para conectarse a Internet a través de WiFi u otros dispositivos, a través de Bluetooth, ya integrados en la placa. La potencia de procesamiento del ESP32 es impresionante, con tres núcleos en su procesador. 
La placa cuenta con un procesador Xtensa® Dual-Core LX6 de 32 bits, que opera a una velocidad máxima de reloj de 240 MHz. Dispone de 448 Kbytes de memoria ROM y 520 Kbytes de memoria RAM. En cuanto a conectividad inalámbrica, maneja un ancho de banda de 2.4 GHz para conectividad a Wi-Fi. Asimismo, incluye conectividad Bluetooth BLE 4.2, lo que permite comunicación de baja energía con otros dispositivos compatibles.
Para la alimentación y comunicación, la placa dispone de un conector micro USB y soporta un rango de voltaje de funcionamiento entre 4.5 y 9 V, sin embargo, se recomienda trabajar con reguladores de voltaje para mantener estabilidad y evitar daños. También cuenta con 11 puertos GPIO, que pueden configurarse con diversas funciones como una señal de Modulación de Ancho de Pulso (PWM o por las siglas en inglés, Pulse Width Modulation), así como un Circuito Inter-Integrado (I2C por las siglas en inglés, Inter-Integrated Circuit) y una Interfaz Periférica en Serie (SPI o del inglés, Serial Peripheral Interface), entre otras. Por último, incluye un ADC, lo que la hace adecuada para proyectos que requieren la lectura de señales analógicas. 

### ¿Cómo funciona?

El ESP32 recibe las señales provenientes de los sensores conectados a sus entradas digitales, analógicas o mediante protocolos de comunicación como **I2C** y **UART**.

Después de obtener las lecturas, ejecuta la lógica de detección para determinar el nivel de riesgo. Dependiendo de las condiciones detectadas, puede activar indicadores, alarmas y actuadores.

También puede transmitir información mediante Wi-Fi utilizando MQTT.

### ¿Cómo se implementará?

El ESP32 estará conectado a los sensores BME680, MQ-2, KY-026 y GPS NEO-6M. También controlará el LCD, LEDs, buzzer, servomotores y bomba de agua.

La comunicación con el servidor se realizará mediante Wi-Fi y MQTT.

### Entrada

- Temperatura.
- Humedad.
- Presión.
- Calidad del aire.
- Humo y gases.
- Detección de flama.
- Coordenadas GPS.
- Estado del pulsador.

### Salida

- Señales para los LED.
- Activación del buzzer.
- Información mostrada en LCD.
- Control de servomotores.
- Control de bomba.
- Datos enviados mediante Wi-Fi/MQTT.

### Función dentro del proyecto

> El ESP32 será el núcleo de procesamiento y control del sistema. Su función será integrar los diferentes sensores, analizar las condiciones ambientales, determinar el nivel de riesgo, generar alertas y ejecutar acciones de respuesta.

<img width="645" height="374" alt="image" src="https://github.com/user-attachments/assets/e3dc79da-c6ec-4249-8039-92741d84da81" />

---

## Sensor BME680

### ¿Qué es?

El **BME680** es un sensor ambiental capaz de medir diferentes variables físicas del entorno, entre ellas **temperatura, humedad y presión atmosférica**, además de proporcionar información relacionada con cambios en la calidad del aire mediante su sensor de gas.

### ¿Cómo funciona?

El sensor obtiene las variables ambientales mediante sus elementos internos y proporciona las mediciones al ESP32. Su comunicación puede realizarse mediante **I2C o SPI**.

En este proyecto, las mediciones serán utilizadas como parte de las variables que permiten evaluar las condiciones ambientales de la vivienda.

### ¿Cómo se implementará?

El BME680 se conectará al ESP32 mediante el protocolo I2C. El microcontrolador realizará lecturas periódicas y utilizará los datos para determinar si existen cambios ambientales anormales.

### Entrada

- Aire del ambiente.
- Temperatura.
- Humedad.
- Presión atmosférica.

### Salida

- Temperatura.
- Humedad.
- Presión.
- Lectura relacionada con calidad del aire/gas.

### Características

- Medición de temperatura.
- Medición de humedad.
- Medición de presión.
- Medición de cambios relacionados con gases/calidad del aire.
- Comunicación I2C/SPI.
- Tamaño reducido.

### Función dentro del proyecto

> El BME680 permitirá conocer las condiciones ambientales dentro del prototipo. Sus mediciones serán utilizadas junto con las lecturas del MQ-2 y KY-026 para identificar condiciones compatibles con un posible incendio.

> **Consideración:** la medición de gas del BME680 no debe interpretarse como una medición certificada de concentración de humo o monóxido de carbono.

<img width="563" height="336" alt="image" src="https://github.com/user-attachments/assets/02fce601-9ce0-4e65-8c3f-fbe5c30e9a95" />

---

## Sensor MQ-2

### ¿Qué es?

El **MQ-2** es un sensor utilizado para detectar cambios en la concentración de determinados gases y humo presentes en el aire. Es comúnmente utilizado en prototipos de detección de gases combustibles y humo.

### ¿Cómo funciona?

El sensor utiliza un elemento sensible cuya resistencia cambia ante la presencia de determinadas sustancias en el ambiente. El módulo proporciona una señal que puede ser interpretada por el ESP32.

La lectura puede variar dependiendo de las condiciones ambientales y requiere un periodo de calentamiento para obtener un comportamiento más estable.

### ¿Cómo se implementará?

El MQ-2 se conectará a una entrada del ESP32. El microcontrolador realizará lecturas periódicas y comparará los valores obtenidos con los umbrales establecidos para el prototipo.

### Entrada

- Aire del ambiente.
- Humo.
- Determinados gases combustibles.

### Salida

- Señal analógica relacionada con la detección.
- Señal digital en módulos que incorporen comparador.

### Características

- Detección de humo.
- Detección de determinados gases.
- Salida analógica.
- Algunos módulos incluyen salida digital.
- Requiere calentamiento.
- Bajo costo.
- Adecuado para prototipos educativos.

### Función dentro del proyecto

> El MQ-2 será utilizado como uno de los principales indicadores para detectar la presencia de humo o cambios en la composición del aire. Su información será combinada con temperatura y detección de flama para disminuir la posibilidad de depender de un único sensor.

### Funciones de programación relacionadas

- `analogRead()`
- `digitalRead()`
- `pinMode()`
- `Serial.begin()`
- `Serial.println()`
- Condiciones `if`.

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/9fab878e-4737-46e2-9b5c-992036c91684" />

---

## Sensor de flama KY-026

### ¿Qué es?

El **KY-026** es un módulo sensor de flama que permite detectar radiación infrarroja asociada con una llama.

### ¿Cómo funciona?

Cuando una fuente de radiación infrarroja característica de una llama se encuentra dentro de su rango de detección, el sensor genera una señal que puede ser interpretada por el ESP32.

### ¿Cómo se implementará?

El sensor será colocado dentro del prototipo de vivienda de manera que tenga un campo de visión adecuado. El ESP32 consultará su estado y utilizará la información como una señal adicional para determinar el nivel de riesgo.

### Entrada

- Radiación infrarroja proveniente del entorno.

### Salida

- Señal digital.
- En determinados módulos, señal analógica.

### Características

- Detección de radiación asociada a llamas.
- Respuesta rápida.
- Interfaz sencilla.
- Requiere orientación adecuada.
- Puede verse afectado por fuentes externas de radiación.

### Función dentro del proyecto

> El KY-026 proporcionará una segunda evidencia relacionada directamente con la posible presencia de una llama. Su utilización junto con el MQ-2 y el BME680 permitirá implementar una detección basada en múltiples variables.

> No se utilizará como único mecanismo de detección.

<img width="780" height="780" alt="image" src="https://github.com/user-attachments/assets/9652eb92-3fe4-47c2-ac86-86c5b3b9eb50" />

---

## Módulo GPS NEO-6M

### ¿Qué es?

El **NEO-6M** es un módulo receptor GPS que permite obtener información relacionada con la posición geográfica del dispositivo.

### ¿Cómo funciona?

El módulo recibe señales provenientes de satélites GPS y calcula información de posicionamiento. Los datos pueden ser enviados al ESP32 mediante comunicación serial UART.

### ¿Cómo se implementará?

El NEO-6M estará conectado al ESP32 mediante sus líneas de comunicación serial. El microcontrolador obtendrá las coordenadas y podrá enviarlas junto con las alertas al servidor.

### Entrada

- Señales provenientes de satélites GPS.

### Salida

- Latitud.
- Longitud.
- Información de posicionamiento.

### Función dentro del proyecto

> El GPS permitirá asociar las alertas y mediciones con una ubicación geográfica. Debido a que el prototipo representa una vivienda fija, su función principal será proporcionar la ubicación de la vivienda o dispositivo, y no determinar en qué habitación se encuentra el incendio.

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/38757863-b6d3-47d0-878f-f7ecdf6f8d9c" />

---

## Pantalla OLED 0.96" I2C

### ¿Qué es?

La pantalla **LCD 16x2** permite mostrar información mediante dos filas de hasta 16 caracteres. La interfaz I2C permite reducir la cantidad de conexiones necesarias con el ESP32.

### ¿Cómo funciona?

El ESP32 envía mediante I2C los caracteres y mensajes que deben mostrarse en la pantalla.

### ¿Cómo se implementará?

La pantalla se instalará en una posición visible del prototipo para mostrar información como:

- Temperatura.
- Humedad.
- Estado del sistema.
- Nivel de riesgo.
- Mensajes de alerta.

### Entrada

- Datos enviados por el ESP32 mediante I2C.

### Salida

- Información visual para el usuario.

### Función dentro del proyecto

> El LCD proporcionará una interfaz local para consultar el estado del sistema sin depender de la aplicación web.

<img width="2000" height="2000" alt="image" src="https://github.com/user-attachments/assets/9e93e044-a89e-4702-a1f5-a562eec3ab3c" />

---

## Buzzer

### ¿Qué es?

El buzzer es un dispositivo electrónico utilizado para producir una señal sonora.

### ¿Cómo funciona?

Al recibir una señal de control del ESP32, el buzzer genera un sonido que permite alertar de manera local a las personas cercanas al prototipo.

### ¿Cómo se implementará?

El ESP32 activará el buzzer cuando se alcance un nivel de riesgo definido como alto o de emergencia.

También podrá utilizarse durante las pruebas para verificar el funcionamiento del sistema.

### Entrada

- Señal de control del ESP32.

### Salida

- Alarma sonora.

### Función dentro del proyecto

> El buzzer funcionará como mecanismo de alerta local ante la detección de condiciones compatibles con un posible incendio.

<img width="1000" height="1000" alt="image" src="https://github.com/user-attachments/assets/40571deb-3011-4a47-b136-da6b4e26e13e" />

---

## Indicadores LED

Se utilizarán tres LED para representar visualmente el estado del sistema.

| LED | Estado representado |
|---|---|
| Verde | Condiciones normales |
| Amarillo | Advertencia |
| Rojo | Riesgo alto o emergencia |

### ¿Cómo se implementarán?

Cada LED se conectará al ESP32 mediante una resistencia de **220 Ω**. El microcontrolador controlará su activación dependiendo del nivel de riesgo calculado.

### Función dentro del proyecto

> Los LED permitirán identificar rápidamente el estado del sistema sin necesidad de consultar la pantalla LCD o la aplicación web.

<img width="268" height="270" alt="image" src="https://github.com/user-attachments/assets/f01eadde-8a1b-40b2-948a-abc2f6836101" />

---

## Servomotores

### ¿Qué son?

Los servomotores son actuadores capaces de posicionarse en diferentes ángulos mediante una señal de control.

### ¿Cómo funcionan?

El ESP32 envía una señal de control al servomotor para establecer una posición determinada.

### ¿Cómo se implementarán?

Se utilizarán servomotores para representar el movimiento de puertas dentro de la vivienda a escala. Dependiendo del estado del sistema, podrán simular su apertura o cierre.

### Entrada

- Señal de control proveniente del ESP32.

### Salida

- Movimiento mecánico.

### Función dentro del proyecto

> Los servomotores representarán mecanismos automatizados de apertura o cierre dentro de la vivienda, permitiendo demostrar cómo el sistema puede ejecutar acciones físicas ante determinadas condiciones.

<img width="1421" height="1175" alt="image" src="https://github.com/user-attachments/assets/2ce82c8a-a8c7-4771-8d0f-19867b6d00ad" />

---

## Bomba de agua de 5 V

### ¿Qué es?

La bomba de agua es un dispositivo electromecánico que permite impulsar agua desde un recipiente hacia otro punto mediante presión y flujo.

### ¿Cómo funciona?

Al recibir alimentación eléctrica, el motor de la bomba genera un movimiento que permite transportar el agua desde un depósito hacia el sistema de aspersión.

### ¿Cómo se implementará?

La bomba se conectará a un depósito de agua y a una manguera que terminará en una boquilla o microaspersor.

El ESP32 controlará su activación mediante un **elemento de conmutación**, como un MOSFET o módulo de relé adecuado. La bomba no deberá conectarse directamente a un GPIO del ESP32.

### Entrada

- Alimentación eléctrica.
- Agua proveniente del depósito.

### Salida

- Flujo de agua hacia la boquilla.

### Función dentro del proyecto

> La bomba representará un mecanismo automático de respuesta ante una condición de emergencia. Cuando se alcance el nivel de riesgo establecido, podrá activarse para suministrar agua al sistema de aspersión.

> **Importante:** este mecanismo es únicamente demostrativo y no constituye un sistema real de extinción de incendios.

<img width="512" height="512" alt="image" src="https://github.com/user-attachments/assets/e358d7d0-52b2-4fba-aec0-8b1d30872373" />

---

## Sistema de aspersión

### ¿Qué es?

El sistema de aspersión estará formado por una pequeña manguera conectada a la bomba y una **boquilla o microaspersor** encargado de distribuir el agua.

### ¿Cómo funciona?

Cuando la bomba se activa, impulsa el agua desde el depósito a través de la manguera. La boquilla distribuye el agua sobre el área seleccionada del prototipo.

### ¿Cómo se implementará?

El sistema se instalará dentro o sobre la vivienda a escala, buscando representar una respuesta automática ante una emergencia.

### Entrada

- Agua impulsada por la bomba.

### Salida

- Agua distribuida mediante aspersión.

### Función dentro del proyecto

> El sistema de aspersión permitirá demostrar visualmente la capacidad del prototipo para activar un mecanismo de respuesta cuando se detecten condiciones de riesgo.

<img width="322" height="322" alt="image" src="https://github.com/user-attachments/assets/b563e45d-0117-4b28-8df3-5c9273a6626c" />

---

## Resistencias de 220 Ω

Las resistencias de **220 Ω** serán utilizadas principalmente para limitar la corriente que circula hacia los LED.

### Función dentro del proyecto

> Su función es proteger los LED y las salidas del ESP32, evitando que circule una corriente excesiva durante su funcionamiento.

<img width="391" height="291" alt="image" src="https://github.com/user-attachments/assets/9c9aa168-92f6-4b55-9201-c5794764b4b1" />

---

## Protoboard

La protoboard permitirá realizar las conexiones eléctricas del prototipo sin necesidad de soldar permanentemente los componentes.

### Función dentro del proyecto

> Facilitará el montaje, modificación y prueba de los sensores y actuadores durante el desarrollo del sistema.

<img width="1000" height="1000" alt="image" src="https://github.com/user-attachments/assets/7304eed9-42c5-42da-8c0f-49ae6d4ebb66" />

---

## Cables jumper

Se utilizarán cables jumper **macho-macho, macho-hembra y hembra-hembra**, dependiendo del tipo de conexión requerido por cada componente.

### Función dentro del proyecto

> Permitirán realizar las conexiones eléctricas entre el ESP32, sensores, actuadores, pantalla y módulos adicionales.

<img width="291" height="289" alt="image" src="https://github.com/user-attachments/assets/2b6b3ae5-bdab-4001-8948-374695015e8d" />

---

## Fuente de alimentación

La fuente de alimentación proporcionará la energía necesaria para el funcionamiento de los componentes.

Debido a que la bomba y algunos actuadores pueden requerir más corriente que la que puede proporcionar directamente el ESP32, se deberá considerar una alimentación independiente o una fuente con capacidad suficiente.

> **Precaución:** las tierras de las fuentes utilizadas para los diferentes módulos deberán conectarse de forma adecuada cuando sea necesario para compartir las señales de control.

<img width="429" height="304" alt="image" src="https://github.com/user-attachments/assets/be923743-c14c-47c8-8281-901a8f5aa6f7" />

---

## Vivienda a escala

### ¿Qué es?

Es una representación física a escala de una vivienda o espacio departamental donde se instalarán los sensores y actuadores.

### Función dentro del proyecto

> La vivienda a escala permitirá demostrar el funcionamiento del sistema en un escenario controlado, simulando las condiciones de una vivienda real. En ella se podrán ubicar los sensores, mostrar las alertas, accionar las puertas mediante servomotores y activar el sistema de aspersión.

---

# Materiales para montaje

Además de los componentes electrónicos, se utilizarán los siguientes materiales:

- Protoboard.
- Cables jumper macho-macho.
- Cables jumper macho-hembra.
- Cables jumper hembra-hembra.
- Resistencias de 220 Ω.
- Cable USB.
- Fuente de alimentación de 5 V.
- Manguera o tubo compatible con la bomba.
- Depósito para agua.
- Boquilla nebulizadora o microaspersor.
- Material para construir la vivienda a escala.
- Cinta aislante.
- Multímetro.
- Elementos de fijación para sensores y cables.

---

# Herramientas de software

| Software o servicio | Utilidad |
|---|---|
| **Arduino IDE** | Programación y carga del firmware del ESP32. |
| **C/C++** | Desarrollo de la lógica de adquisición, procesamiento y control. |
| **Monitor Serial** | Visualización de lecturas y mensajes durante las pruebas. |
| **MQTT** | Comunicación entre el ESP32 y el servidor. |
| **MQTT Broker** | Intermediario para recibir y distribuir los mensajes MQTT. |
| **Spring Boot** | Desarrollo del backend encargado de procesar información y proporcionar servicios al sistema. |
| **REST API** | Permitir consultas y envío de comandos entre la aplicación web y el backend. |
| **MySQL** | Almacenamiento de mediciones, alertas y eventos. |
| **HTML** | Estructura de la aplicación web. |
| **CSS** | Diseño y presentación visual de la aplicación web. |
| **JavaScript** | Interacción con la API, actualización de información y control desde la interfaz. |
| **GitHub** | Control de versiones, almacenamiento del código y documentación del proyecto. |

---

# Comunicación entre los componentes

La comunicación general del sistema seguirá la siguiente arquitectura:

```text
┌──────────────────────────────┐
│          SENSORES            │
│                              │
│ BME680   MQ-2   KY-026       │
│ GPS NEO-6M                   │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│            ESP32             │
│                              │
│ Adquisición                  │
│ Procesamiento                │
│ Evaluación de riesgo         │
│ Control de actuadores        │
└──────────────┬───────────────┘
               │ Wi-Fi
               ▼
┌──────────────────────────────┐
│        MQTT BROKER           │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       SPRING BOOT            │
│          Backend             │
│          REST API            │
└──────────────┬───────────────┘
               │
        ┌──────┴──────┐
        ▼             ▼
   ┌─────────┐   ┌────────────┐
   │  MySQL  │   │ Aplicación │
   │         │   │    Web     │
   └─────────┘   └────────────┘



## Referencia

Chow Díaz, S. Y., Cuthbert Moreno, A. A., Sambola, D.-M., & Flores-Pacheco, J. A. (2023). Sistema de alerta temprana para la reducción de riesgos de incendios en viviendas. *Nexo Revista Científica, 36*(03), 241–251. https://doi.org/10.5377/nexo.v36i03.16446