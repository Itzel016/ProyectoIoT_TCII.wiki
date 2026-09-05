## 1. Internet de las Cosas aplicado al proyecto

El Internet de las Cosas, conocido como IoT por sus siglas en inglés (Internet of Things), se refiere a la conexión de objetos físicos con redes y servicios digitales para recopilar, transmitir y procesar información. Estos objetos pueden incorporar sensores para conocer las condiciones de su entorno, así como actuadores que les permiten ejecutar una acción determinada.

En este proyecto, el concepto de IoT se aplica mediante un dispositivo basado en ESP32 que monitorea continuamente las condiciones ambientales en el interior de una vivienda. El sistema obtiene información relacionada con la temperatura, humedad, presión, calidad del aire, presencia de humo, gases y detección de llama. También obtiene la ubicación geográfica del dispositivo mediante un módulo GPS.

La información recopilada no permanece únicamente dentro del ESP32, sino que se transmite por medio de una red Wi-Fi hacia otros servicios. Esto permite visualizar las mediciones desde una aplicación web, conservar un historial en una base de datos y generar alertas cuando se detectan condiciones que puedan estar relacionadas con un posible incendio.

Además del monitoreo, el sistema incluye actuadores que pueden ejecutar diferentes acciones de respuesta, como activar una bomba de agua, encender indicadores visuales, emitir una alerta sonora o mover servomotores para representar la apertura de puertas.