
La implementación de un sistema IoT para el monitoreo de temperatura, humo y gases dentro de una vivienda permitirá detectar oportunamente condiciones que puedan estar relacionadas con un incendio. El sistema podrá generar alertas para informar al usuario sobre una posible situación de riesgo, lo que permitirá mejorar el tiempo de respuesta ante una emergencia.

---

## 1.1 Antecedentes

Los sistemas tradicionales de detección de incendios utilizan dispositivos como detectores de humo, temperatura o llama para identificar condiciones relacionadas con la presencia de fuego. Aunque estos mecanismos permiten generar alertas, la incorporación de tecnologías IoT permite ampliar sus capacidades mediante la conexión de los dispositivos a una red y la transmisión de información hacia plataformas de monitoreo.

La utilización de microcontroladores con conectividad inalámbrica permite construir sistemas de bajo costo capaces de adquirir información de diferentes sensores y enviarla a servicios externos. En este contexto, protocolos como MQTT resultan adecuados para sistemas IoT debido a su modelo de comunicación basado en publicación y suscripción, permitiendo separar los dispositivos que generan información de los servicios que la reciben y procesan.

El presente proyecto toma estos principios como base para desarrollar un prototipo que combine **detección ambiental, comunicación IoT, almacenamiento de información, visualización web y control de actuadores**.

---

## 1.2 Planteamiento del problema

Una situación de incendio dentro de una vivienda puede comenzar con cambios ambientales que no siempre son detectados inmediatamente por las personas. La presencia de humo, gases, un aumento considerable de temperatura o una fuente de llama puede evolucionar rápidamente y generar daños materiales o poner en riesgo a las personas.

El problema que se plantea consiste en desarrollar un sistema capaz de **monitorear continuamente diferentes condiciones ambientales**, identificar patrones asociados con situaciones de riesgo y generar una respuesta tanto local como remota.

Además de detectar una posible situación de incendio, se busca que el sistema pueda proporcionar información al usuario mediante una aplicación web y conservar un historial de las mediciones y eventos generados. Esto permitirá no solamente conocer el estado actual del sistema, sino también consultar información registrada anteriormente.

---

## 1.3 Justificación

El desarrollo de este proyecto permite aplicar los conocimientos relacionados con **Internet de las Cosas, sistemas embebidos, sensores, comunicaciones inalámbricas, protocolos IoT, bases de datos, desarrollo backend y desarrollo web** dentro de una problemática concreta.

La integración de diferentes sensores permite obtener información desde distintas fuentes, mientras que el ESP32 proporciona una plataforma para procesar las lecturas y controlar los actuadores. El uso de MQTT permite establecer la comunicación entre el dispositivo y el servidor, mientras que Spring Boot, MySQL y una API REST permiten construir una infraestructura para gestionar y consultar la información.

Por otra parte, la incorporación de actuadores como aspersores y servomotores permite ampliar el proyecto desde un sistema exclusivamente de monitoreo hacia un prototipo capaz de ejecutar acciones de respuesta. La aplicación web proporciona además una interfaz centralizada para consultar el estado del sistema, visualizar información histórica y controlar determinadas funciones.

De esta manera, el proyecto representa una oportunidad para desarrollar una solución tecnológica de bajo costo que permita demostrar, a nivel académico, cómo pueden integrarse diferentes tecnologías para construir un sistema IoT orientado a la detección y respuesta ante posibles incendios.

---

## 1.4 Objetivo general

Desarrollar un **prototipo de sistema IoT para la detección y monitoreo de posibles incendios en el interior de una vivienda**, mediante la integración de sensores ambientales, un ESP32, comunicación Wi-Fi mediante MQTT, un backend desarrollado con Spring Boot, una API REST, una base de datos MySQL, una aplicación web y actuadores para generar mecanismos de alerta y respuesta.

---

## 1.5 Objetivos específicos

* Integrar sensores capaces de obtener información relacionada con temperatura, humedad, presión, humo, gases y presencia de llama.
* Implementar un ESP32 como unidad central para la adquisición y procesamiento de los datos.
* Incorporar un módulo GPS para obtener las coordenadas geográficas asociadas al sistema.
* Implementar comunicación inalámbrica mediante Wi-Fi y el protocolo MQTT.
* Configurar un broker MQTT para gestionar el intercambio de información entre el dispositivo y el servidor.
* Desarrollar un backend utilizando Spring Boot para recibir, procesar y administrar la información generada por el sistema.
* Implementar una **API REST** para consultar mediciones, alertas, ubicación y estados del sistema, así como gestionar comandos dirigidos a los actuadores.
* Diseñar una base de datos MySQL para almacenar mediciones, alertas, eventos, ubicación y estados de los actuadores.
* Desarrollar una aplicación web mediante HTML, CSS y JavaScript para el monitoreo y visualización de la información.
* Incorporar mecanismos de alerta local mediante buzzer, LEDs y pantalla LCD.
* Integrar una bomba de agua y aspersores como mecanismo de respuesta demostrativo ante condiciones de riesgo.
* Incorporar servomotores para representar mecanismos de apertura y cierre de puertas.
* Permitir el control de determinados actuadores desde la aplicación web mediante comunicación bidireccional.
* Realizar pruebas para evaluar el funcionamiento de los sensores, comunicación MQTT, backend, base de datos, aplicación web y actuadores.

---

## 1.6 Alcance

El proyecto contempla el desarrollo de un **prototipo funcional a escala** capaz de adquirir información de diferentes sensores, procesarla mediante un ESP32, transmitirla utilizando MQTT, almacenarla mediante un backend con Spring Boot y MySQL, y visualizarla mediante una aplicación web.

El sistema permitirá generar alertas locales y ejecutar acciones mediante actuadores ante determinadas condiciones definidas durante el desarrollo. También permitirá consultar información histórica y controlar determinadas funciones desde la aplicación web.

El prototipo se plantea con fines **académicos y demostrativos**. Los mecanismos de aspersión y actuación representan una respuesta experimental a las condiciones detectadas y no sustituyen sistemas profesionales certificados de detección, alarma o extinción de incendios.

## 1.7 Hipótesis

La incorporación de diversos sensores ambientales dentro de un sistema IoT basado en el uso de una ESP32, facilitará la identificación de situaciones ambientales que podrían provocar un incendio en el interior de una vivienda, además de activar alertas y generar respuestas de manera automática. Al integrar funciones programadas como las mediciones de temperatura, humo, gases, así como la detección de fuego, el prototipo experimental podrá evaluar diferentes grados de riesgo y enviar la información de manera oportuna al usuario que gestione el sistema a través a una aplicación web a través del protocolo MQTT, disminuyendo la necesidad de depender únicamente de un solo indicador de detección