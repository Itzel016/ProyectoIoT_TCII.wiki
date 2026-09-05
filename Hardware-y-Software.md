<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Materiales y componentes</h1><p>Para desarrollar el prototipo del <strong>Sistema IoT para la Detección de Incendios en el Interior de una Vivienda</strong>, se utilizarán diferentes componentes electrónicos destinados a la adquisición de variables ambientales, procesamiento de información, generación de alertas y ejecución de acciones de respuesta.</p><p>El sistema integra sensores de <strong>temperatura, humedad, presión, calidad del aire, humo, gases y presencia de flama</strong>, además de un módulo GPS para obtener la ubicación geográfica del dispositivo. La información será procesada por un <strong>ESP32</strong>, que determinará el nivel de riesgo y controlará los diferentes actuadores.</p><p>Como mecanismos de respuesta se utilizarán <strong>LED, buzzer, pantalla LCD, servomotores y una bomba de agua conectada a un sistema de aspersión</strong>, permitiendo representar diferentes acciones ante una posible situación de incendio.</p><blockquote><p><strong>Nota:</strong> El prototipo tiene fines académicos y demostrativos. Los sensores utilizados no sustituyen detectores de humo, gas o sistemas contra incendios certificados para una vivienda real.</p></blockquote><hr><h2>Componentes principales</h2>
Cantidad | Componente | Modelo | Función
-- | -- | -- | --
1 | Microcontrolador | ESP32 DevKit V1 | Adquirir y procesar las lecturas de los sensores, evaluar el nivel de riesgo, controlar actuadores y establecer comunicación mediante Wi-Fi.
1 | Sensor ambiental | BME680 | Medir temperatura, humedad, presión y cambios relacionados con la calidad del aire.
1 | Sensor de humo y gases | MQ-2 | Detectar cambios asociados con humo y determinados gases combustibles o inflamables.
1 | Sensor de flama | KY-026 | Detectar radiación infrarroja asociada con la presencia de una llama.
1 | Módulo GPS | NEO-6M | Obtener las coordenadas geográficas del dispositivo.
1 | Pantalla | LCD 16x2 I2C | Mostrar localmente las mediciones, estado del sistema y nivel de riesgo.
1 | Buzzer | Buzzer activo | Generar una alarma sonora ante condiciones de riesgo.
3 | LED | Verde, amarillo y rojo | Representar visualmente los diferentes niveles de riesgo.
1 | Pulsador | Push button | Permitir realizar pruebas y silenciar o restablecer la alarma según la lógica implementada.
1 | Bomba de agua | Bomba DC de 5 V | Impulsar agua hacia el sistema de aspersión como mecanismo demostrativo de respuesta.
1 | Sistema de aspersión | Microaspersor / boquilla nebulizadora | Distribuir el agua proporcionada por la bomba.
2 | Servomotor | Servo compatible con ESP32 | Representar la apertura o cierre de puertas dentro del prototipo.
Varios | Resistencias | 220 Ω | Limitar la corriente de los LED y protegerlos.
1 | Protoboard | Tamaño mediano | Facilitar el montaje temporal de los componentes electrónicos.
Varios | Cables | Jumper M-M, M-H y H-H | Realizar las conexiones eléctricas entre sensores, actuadores y ESP32.
1 | Cable USB | Compatible con ESP32 | Programar y alimentar el microcontrolador.
1 | Fuente de alimentación | 5 V | Proporcionar alimentación a los componentes que lo requieran.
1 | Depósito | Recipiente para agua | Almacenar el agua utilizada por la bomba durante la demostración.
1 | Vivienda a escala | Prototipo físico | Representar el espacio interior de una vivienda para realizar las pruebas del sistema.

<hr><h1>Comunicación entre los componentes</h1><p>La comunicación general del sistema seguirá la siguiente arquitectura:</p><pre><code class="language-text">┌──────────────────────────────┐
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
</code></pre><p>Para el control remoto de los actuadores, la comunicación seguirá el sentido inverso:</p><pre><code class="language-text">Aplicación Web
      │
      ▼
  REST API
      │
      ▼
 Spring Boot
      │
      ▼
 MQTT Broker
      │
      ▼
    ESP32
      │
      ├──────► Buzzer
      ├──────► LED
      ├──────► LCD
      ├──────► Servomotores
      └──────► Bomba de agua
</code></pre><hr><h1>Componentes opcionales para futuras versiones</h1><p>El sistema podrá ampliarse posteriormente con componentes adicionales como:</p><ul><li><p>Detector de humo certificado.</p></li><li><p>Sensor de monóxido de carbono.</p></li><li><p>Cámara para verificación visual.</p></li><li><p>Memoria microSD para almacenamiento local.</p></li><li><p>Batería de respaldo.</p></li><li><p>Módulo GSM/4G para comunicación cuando no exista Wi-Fi.</p></li><li><p>Pantalla OLED.</p></li><li><p>Aplicación móvil.</p></li><li><p>Sensor adicional de temperatura.</p></li><li><p>Mayor cantidad de sensores distribuidos en diferentes habitaciones.</p></li></ul><p>La incorporación de nuevos componentes deberá realizarse considerando la capacidad de alimentación del sistema, disponibilidad de pines del ESP32, protocolos de comunicación, aislamiento eléctrico y requisitos de seguridad.</p></body></html><!--EndFragment-->
</body>
</html>

## Referencia

Chow Díaz, S. Y., Cuthbert Moreno, A. A., Sambola, D.-M., & Flores-Pacheco, J. A. (2023). Sistema de alerta temprana para la reducción de riesgos de incendios en viviendas. *Nexo Revista Científica, 36*(03), 241–251. https://doi.org/10.5377/nexo.v36i03.16446