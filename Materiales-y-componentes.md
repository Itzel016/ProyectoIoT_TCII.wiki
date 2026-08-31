Estos son los elementos empleados en el proyecto

# Materiales y componentes

Para desarrollar el prototipo del sistema IoT de detección de incendios se utilizaron componentes electrónicos capaces de medir temperatura, humo, gases y presencia de flama. También se incorporaron elementos para procesar la información y emitir alertas en notificaciones.

## Componentes principales

| Cantidad | Componente | Modelo sugerido | Función |
|---:|---|---|---|
| 1 | Microcontrolador | ESP32 DevKit | Recibir y procesar las lecturas de los sensores, controlar las alarmas y enviar información mediante Wi-Fi. |
| 1 | Sensor de humo y gas | MQ-2 | Detectar humo y gases inflamables como gas LP, metano y butano. |
| 1 | Sensor de flama | KY-026 | Identificar radiación infrarroja relacionada con la presencia de una llama. |
| 1 | Sensor de temperatura y humedad | DHT11 o DHT22 | Monitorear cambios de temperatura y humedad dentro de la vivienda. |
| 1 | Alarma sonora | Buzzer activo | Emitir una señal audible cuando se detecte una condición de riesgo. |
| 3 | Indicadores luminosos | LED verde, amarillo y rojo | Representar visualmente el estado normal, de advertencia o de peligro. |
| 3 | Resistencias | 220 Ω | Limitar la corriente que circula por los LED. |
| 1 | Protoboard | Tamaño mediano | Permitir la conexión temporal de los componentes sin necesidad de soldarlos. |
| Varios | Cables de conexión | Jumper macho-macho y macho-hembra | Comunicar eléctricamente el ESP32 con los sensores y actuadores. |
| 1 | Cable de alimentación | USB compatible con ESP32 | Programar y alimentar el microcontrolador. |
| 1 | Fuente de alimentación | 5 V regulados | Proporcionar energía estable al prototipo. |
| 1 | Carcasa | Caja plástica con ventilación | Proteger los componentes sin impedir que los sensores analicen el ambiente. |

## Descripción de los componentes

### ESP32

El ESP32 será el componente principal del sistema. Se encargará de leer los sensores, comparar los valores con los niveles establecidos y determinar si existe una posible condición de riesgo.

Se seleccionó porque incorpora conexión Wi-Fi y Bluetooth, cuenta con entradas analógicas y digitales y posee suficiente capacidad para controlar varios sensores y actuadores. Su conectividad permitirá enviar las mediciones y alertas a una plataforma IoT.

### Sensor MQ-2

El MQ-2 permite identificar la presencia aproximada de humo y diferentes gases inflamables, como gas LP, metano y butano. Su función será advertir la existencia de humo o una posible fuga de gas dentro de la vivienda.

Este sensor requiere un periodo de calentamiento y calibración antes de obtener lecturas estables. Debido a que es un componente para prototipos, no sustituye a un detector de humo o gas certificado.

> **Precaución:** el calentador del módulo MQ-2 normalmente requiere 5 V, mientras que las entradas del ESP32 trabajan con un máximo de 3.3 V. Antes de conectar su salida analógica se deberá revisar el módulo y utilizar un divisor de voltaje cuando sea necesario.

### Sensor de flama KY-026

El sensor KY-026 detecta radiación infrarroja producida por una llama. Se utilizará como una señal complementaria para comprobar la posible presencia de fuego.

Su funcionamiento depende de que la llama se encuentre dentro de su campo de visión. Por este motivo, no debe utilizarse como el único mecanismo de detección.

### Sensor DHT11 o DHT22

Este sensor permitirá medir la temperatura y la humedad del ambiente. Un incremento considerable de temperatura puede representar una condición anormal, especialmente cuando también se detecta humo, gas o una flama.

El DHT11 es económico y suficiente para una demostración básica. El DHT22 puede utilizarse si se requiere mayor precisión y un intervalo de medición más amplio.

### Buzzer

El buzzer funcionará como alarma local. Cuando el ESP32 detecte una condición peligrosa, lo activará para alertar a las personas que se encuentren dentro de la vivienda.

La alarma local deberá funcionar aunque el sistema no tenga conexión a Internet.

### Indicadores LED

Los indicadores LED mostrarán el estado del sistema:

- **LED verde:** funcionamiento normal.
- **LED amarillo:** advertencia o lectura ambiental anormal.
- **LED rojo:** posible situación de incendio y alarma activada.

## Materiales para montaje

Además de los componentes electrónicos, se necesitarán los siguientes materiales:

- Protoboard.
- Cables jumper.
- Resistencias de 220 Ω.
- Cable USB.
- Fuente regulada de 5 V.
- Cautín y soldadura, únicamente para la versión final.
- Placa perforada o PCB, si se construye un montaje permanente.
- Caja plástica con aberturas para ventilación.
- Tornillos, separadores y cinta aislante.
- Multímetro para verificar voltajes y continuidad.

## Herramientas de software

| Software o servicio | Utilidad |
|---|---|
| Arduino IDE | Programación y carga del código en el ESP32. |
| Lenguaje C/C++ | Lectura de sensores y programación de la lógica de detección. |
| Monitor serial | Visualización y comprobación de las mediciones durante las pruebas. |
| Firebase, ThingSpeak o ThingsBoard | Almacenamiento y visualización remota de los datos. |
| Fritzing | Elaboración del diagrama de conexiones del circuito. |
| GitHub | Control de versiones, almacenamiento del código y documentación del proyecto. |

La plataforma IoT definitiva será seleccionada de acuerdo con los requerimientos del proyecto. Para la primera versión se priorizarán la lectura de sensores y la activación de la alarma local.

## Componentes opcionales

En versiones posteriores se podrían incorporar:

- Pantalla OLED para mostrar las mediciones.
- Módulo GSM para enviar mensajes cuando no exista Wi-Fi.
- Memoria microSD para guardar información sin conexión.
- Relé para controlar un extractor.
- Batería de respaldo.
- Sensor de monóxido de carbono.
- Aplicación móvil para recibir notificaciones.
- Cámara para comprobar visualmente la presencia de fuego.

Los actuadores que controlen equipos eléctricos, válvulas o sistemas de extinción necesitarán aislamiento, protecciones y una revisión técnica adicional.

## Referencia

Chow Díaz, S. Y., Cuthbert Moreno, A. A., Sambola, D.-M., & Flores-Pacheco, J. A. (2023). Sistema de alerta temprana para la reducción de riesgos de incendios en viviendas. *Nexo Revista Científica, 36*(03), 241–251. https://doi.org/10.5377/nexo.v36i03.16446