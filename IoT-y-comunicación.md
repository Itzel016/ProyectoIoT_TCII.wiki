## 1. Internet de las Cosas aplicado al proyecto

El Internet de las Cosas, conocido como IoT por sus siglas en inglés (Internet of Things), se refiere a la conexión de objetos físicos con redes y servicios digitales para recopilar, transmitir y procesar información. Estos objetos pueden incorporar sensores para conocer las condiciones de su entorno, así como actuadores que les permiten ejecutar una acción determinada.

En este proyecto, el concepto de IoT se aplica mediante un dispositivo basado en ESP32 que monitorea continuamente las condiciones ambientales en el interior de una vivienda. El sistema obtiene información relacionada con la temperatura, humedad, presión, calidad del aire, presencia de humo, gases y detección de llama. También obtiene la ubicación geográfica del dispositivo mediante un módulo GPS.

La información recopilada no permanece únicamente dentro del ESP32, sino que se transmite por medio de una red Wi-Fi hacia otros servicios. Esto permite visualizar las mediciones desde una aplicación web, conservar un historial en una base de datos y generar alertas cuando se detectan condiciones que puedan estar relacionadas con un posible incendio.

Además del monitoreo, el sistema incluye actuadores que pueden ejecutar diferentes acciones de respuesta, como activar una bomba de agua, encender indicadores visuales, emitir una alerta sonora o mover servomotores para representar la apertura de puertas.

## 2. Elementos que participan en la comunicación

La comunicación del sistema estará formada por diferentes componentes electrónicos y de software. Cada uno participará en la recopilación, transmisión, procesamiento o visualización de la información.

Los sensores serán los encargados de obtener las variables ambientales relacionadas con una posible situación de incendio. El ESP32 recibirá estas mediciones y funcionará como el principal dispositivo de procesamiento y comunicación. Por otra parte, el servidor tendrá la función de recibir y administrar la información, mientras que la aplicación web permitirá presentarla al usuario.

De manera general, los elementos que participarán en la comunicación serán:

* Sensores ambientales y de detección.
* Microcontrolador ESP32.
* Red Wi-Fi.
* Broker MQTT.
* Backend desarrollado con Spring Boot.
* Base de datos MySQL.
* API REST.
* Aplicación web.
* Actuadores de alerta y respuesta.

La manera específica en que se comunicarán estos componentes se definirá conforme avance el desarrollo y se realicen las primeras pruebas del prototipo.

## 3. Función del ESP32 dentro del sistema

El ESP32 funcionará como la unidad central de la parte electrónica del proyecto. Su función será recibir las señales generadas por los sensores, procesar inicialmente las mediciones y establecer una conexión con los servicios externos mediante Wi-Fi.

Además de transmitir la información, el ESP32 podrá controlar los actuadores incluidos en el prototipo, y dependiendo de las condiciones detectadas, podrá encender indicadores, activar una alerta sonora, mostrar mensajes en la pantalla LCD, controlar la bomba de agua o mover los servomotores.

La conexión inalámbrica que viene integrada con del ESP32 permite utilizarlo en aplicaciones IoT sin incorporar un módulo Wi-Fi adicional, es por ello que sirve como una alternativa adecuada para desarrollar un sistema de monitoreo experimental y de manera académica.

## 4. Empleo de la comunicación Wi-Fi

La comunicación a través de Wi-Fi facilitará la vinculación del ESP32 con el sistema software del proyecto. Esta vinculación permitirá el envío de los datos recogidos y la recepción de comandos relacionados con los dispositivos de control.

La utilización de una red sin cables eliminará la obligación de tener una conexión física entre el prototipo y el servidor. Esto permitirá colocar el aparato en varias ubicaciones dentro del espacio de prueba, siempre que haya señal de la red. Sin embargo, la función remota dependerá de la calidad de la conexión Wi-Fi (Dependiendo de la intensidad así como la calidad de conexión), se prevé que las funciones esenciales de detección y aviso local seguirán funcionando desde el ESP32, incluso ante una falla momentánea de la conexión.

## 5. Protocolo MQTT

MQTT (Message Queuing Telemetry Transport) es un protocolo de comunicación utilizado en sistemas de Internet de las Cosas. Se caracteriza por utilizar mensajes pequeños y requerir pocos recursos para su funcionamiento, lo cual es más fácil de integrar especialmente en dispositivos como el ESP32.

En el proyecto, MQTT podrá utilizarse para enviar las mediciones y datos que vaya recolectando el prototipo, al igual que puede enviar instrucciones relacionadas con el control de los actuadores.

Su funcionamiento se basa en un modelo de publicación y suscripción. Esto quiere decir que el ESP32 podrá publicar los datos obtenidos en diferentes canales de comunicación, mientras que el servidor estará suscrito para recibirlos, y entre ambos enlaces se encontrará un broker MQTT, encargado de recibir los mensajes y entregarlos a los dispositivos o servicios correspondientes.

