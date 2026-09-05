# Sistema IoT para la Detección de Incendios en el Interior de una Vivienda

##  Descripción del proyecto

**FireAlert** es un prototipo orientado al monitoreo continuo de las condiciones ambientales de una vivienda y a la detección temprana de posibles situaciones de incendio. El sistema integra un **ESP32** como unidad principal de procesamiento y control, junto con un **BME680** para medir temperatura, humedad, presión y variaciones relacionadas con la calidad del aire, un **MQ-2** para la detección de humo y determinados gases, y un **sensor de llama KY-026** para identificar la presencia de una fuente de fuego. Además, se incorpora un **módulo GPS NEO-6M** para obtener las coordenadas geográficas asociadas al dispositivo y complementar la información del sistema.

A partir de las lecturas obtenidas por los sensores, el ESP32 realiza un procesamiento inicial de los datos y determina el nivel de riesgo de acuerdo con las condiciones detectadas. El sistema utiliza diferentes variables y combinaciones de sensores para reducir la dependencia de una única medición y generar una respuesta ante condiciones que puedan ser compatibles con un posible incendio. Dependiendo del nivel de riesgo identificado, se podrán activar diferentes mecanismos de alerta y respuesta, permitiendo que el sistema no solo realice funciones de monitoreo, sino también de **actuación ante situaciones de emergencia**.

Los datos obtenidos por los sensores son transmitidos mediante **Wi-Fi utilizando el protocolo MQTT (Message Queuing Telemetry Transport)**, basado en un modelo de comunicación de publicación y suscripción (*publish/subscribe*). El ESP32 funciona como dispositivo publicador de las mediciones y eventos, enviando la información a diferentes *topics* MQTT, mientras que un **broker MQTT** actúa como intermediario de comunicación. El servidor se suscribe a los *topics* correspondientes para recibir los datos, procesarlos y almacenarlos, permitiendo establecer una comunicación eficiente entre el dispositivo IoT y los servicios de software.

La información recibida mediante MQTT será gestionada por un **backend desarrollado con Spring Boot**, encargado de procesar los mensajes, aplicar la lógica correspondiente, administrar las mediciones y comunicarse con la base de datos. El sistema incorporará una **API REST**, mediante la cual la aplicación web podrá realizar consultas de las mediciones actuales e históricas, obtener información de las alertas, consultar la ubicación del dispositivo y enviar comandos hacia los actuadores. La información será almacenada en una **base de datos MySQL**, permitiendo conservar un historial de mediciones, eventos, alertas y estados del sistema para su posterior consulta y análisis.

Como interfaz de monitoreo se desarrollará una **aplicación web utilizando HTML, CSS y JavaScript**, que permitirá visualizar de manera clara el estado general de la vivienda y las variables obtenidas por los sensores. El panel podrá mostrar información como temperatura, humedad, presión, presencia de humo o gases, detección de llama, ubicación mediante GPS, nivel de riesgo, estado de conexión, historial de mediciones y registro de alertas. Además, la aplicación podrá proporcionar controles para consultar el estado y operar determinados actuadores de forma manual cuando sea necesario.

El sistema también incorpora **actuadores para ejecutar acciones de respuesta ante condiciones de riesgo**. Entre ellos se contempla una **bomba de agua de corriente directa de 5 V conectada a uno o varios aspersores**, que podrá activarse para realizar una demostración de un mecanismo de rociado; **servomotores**, destinados a representar la apertura y cierre de puertas dentro de la vivienda; así como un **buzzer, LEDs indicadores y una pantalla OLED de  0.96"** para proporcionar alertas y retroalimentación local. Estos actuadores podrán ser controlados directamente por el ESP32 de acuerdo con el nivel de riesgo detectado y, cuando corresponda, mediante comandos enviados desde la aplicación web a través de la API REST y MQTT.

El propósito del proyecto es desarrollar una solución **IoT de bajo costo, funcional, escalable y orientada a la demostración académica**, que integre dispositivos electrónicos, sensores ambientales, actuadores, comunicación inalámbrica, protocolo MQTT, desarrollo de backend, API REST, almacenamiento de datos y una interfaz web. El sistema busca demostrar cómo diferentes tecnologías pueden integrarse para realizar el monitoreo de una vivienda, identificar condiciones anormales, generar alertas y ejecutar acciones de respuesta ante posibles situaciones de incendio.


## Organización de la Wiki

Esta wiki contiene la documentación necesaria para comprender el análisis, diseño, desarrollo, implementación y funcionamiento del **Sistema IoT para la Detección de Incendios en el Interior de una Vivienda**. La información se encuentra organizada en diferentes secciones para facilitar la consulta de cada componente del proyecto.

### 1. [Introducción](https://github.com/Itzel016/ProyectoIoT_TCII/wiki/Introducci%C3%B3n)

Información general del proyecto, antecedentes, problemática, justificación, objetivo general y objetivos específicos.

### 2. [Análisis del problema](https://github.com/Itzel016/ProyectoIoT_TCII/wiki/An%C3%A1lisis-del-problema)

Descripción de la problemática que se busca solucionar, necesidades identificadas, usuarios involucrados, alcance y limitaciones del sistema.

### 3. [Requerimientos](https://chatgpt.com/c/Requerimientos)

Definición de los requerimientos funcionales y no funcionales, restricciones, características y condiciones que debe cumplir el sistema.

### 4. [Arquitectura del sistema](https://github.com/Itzel016/ProyectoIoT_TCII/wiki/Arquitectura-del-sistema)

Descripción de la arquitectura general del sistema, componentes que lo conforman, flujo de información y comunicación entre sensores, ESP32, servidor, base de datos y aplicación web.

### 5. [Hardware y Software](https://github.com/Itzel016/ProyectoIoT_TCII/wiki/Hardware-y-Software)

Documentación de los componentes físicos utilizados en el prototipo, incluyendo **ESP32, BME680, MQ-2, KY-026, GPS NEO-6M, buzzer, LEDs, OLED 0.96"**, conexiones y diagramas de circuitos.
Descripción del software utilizado para el desarrollo del proyecto, estructura del código del ESP32, procesamiento de datos, backend, base de datos y aplicación web.

### 6. [IoT y comunicación](https://github.com/Itzel016/ProyectoIoT_TCII/wiki/IoT-y-comunicaci%C3%B3n)

Explicación de la comunicación IoT mediante **Wi-Fi y MQTT**, incluyendo el funcionamiento del broker MQTT, publicación y suscripción de mensajes, definición de *topics* y flujo de datos entre el ESP32 y el servidor.

### 7. [Monitoreo y alertas](https://github.com/Itzel016/ProyectoIoT_TCII/wiki/Monitoreo-y-Alertas)

Descripción del sistema de monitoreo, variables supervisadas, niveles de riesgo, generación de alertas locales mediante buzzer y LEDs, así como la visualización de eventos en la aplicación web.

### 8. [Pruebas](https://github.com/Itzel016/ProyectoIoT_TCII/wiki/Pruebas)

Documentación de las pruebas realizadas al hardware y software, pruebas de comunicación MQTT, funcionamiento de los sensores, detección de condiciones de riesgo y resultados obtenidos.

### 9. [Evidencias](https://github.com/Itzel016/ProyectoIoT_TCII/wiki/Evidencias)

Recopilación de fotografías, capturas de pantalla, diagramas, pruebas de funcionamiento y demás evidencias obtenidas durante el desarrollo del proyecto.

### 10. [Equipo de trabajo](https://github.com/Itzel016/ProyectoIoT_TCII/wiki/Equipo-de-trabajo)

Información de los integrantes del proyecto, roles asignados, responsabilidades y actividades realizadas por cada participante.

### 11. [Desarrollo del proyecto](https://github.com/Itzel016/ProyectoIoT_TCII/wiki/Desarrollo-del-proyecto)

Registro de las etapas de desarrollo, avances, actividades realizadas, implementación de componentes y evolución del sistema.

### 12. [Referencias](https://github.com/Itzel016/ProyectoIoT_TCII/wiki/Referencias)

Fuentes bibliográficas, documentación técnica, artículos, manuales y recursos consultados durante el desarrollo del proyecto.



### Estructura general del proyecto

 <img width="1030" height="2558" alt="image" src="https://github.com/user-attachments/assets/7b146a3e-d686-4399-87b7-c59b96b9930d" />


##  Importancia del sistema

La detección temprana de condiciones asociadas a un incendio puede ser fundamental para permitir una respuesta rápida. Por ello, la integración de tecnologías IoT permite complementar los sistemas tradicionales de detección mediante **monitoreo continuo, comunicación remota y generación de alertas**.

El proyecto busca demostrar cómo la integración de **sensores, sistemas embebidos y tecnologías IoT** puede utilizarse para desarrollar una solución de monitoreo orientada a la seguridad dentro de una vivienda.

> **Nota:** Este sistema se plantea como un proyecto académico y de prototipado. No debe considerarse un sustituto de detectores de humo, alarmas contra incendios o sistemas de seguridad certificados.
