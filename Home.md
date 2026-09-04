# Sistema IoT para la Detección de Incendios en el Interior de una Vivienda

##  Descripción del proyecto

El **Sistema IoT para la Detección de Incendios en el Interior de una Vivienda** es una solución orientada a la identificación temprana de condiciones que puedan representar un riesgo de incendio dentro de un hogar.

El sistema integra **sensores, un microcontrolador y tecnologías de comunicación IoT** para monitorear variables ambientales como temperatura, humo y presencia de gases o llama. La información obtenida es procesada para determinar el nivel de riesgo y generar alertas cuando se detecten condiciones anormales.

Además de proporcionar una **alarma local**, el sistema busca permitir el monitoreo remoto mediante una plataforma o aplicación, de manera que el usuario pueda conocer el estado de la vivienda y recibir notificaciones ante una posible situación de emergencia.

## Objetivo

Desarrollar un sistema IoT capaz de **monitorear las condiciones ambientales del interior de una vivienda, detectar indicios asociados a un posible incendio y generar alertas oportunas al usuario**, contribuyendo a una respuesta temprana ante situaciones de riesgo.

##  ¿Cómo funciona?

El sistema obtiene información mediante sensores instalados en diferentes áreas de la vivienda. Estos datos son enviados al microcontrolador, donde son procesados y evaluados.

De acuerdo con las lecturas obtenidas, el sistema determina el estado de la vivienda:

*  **Estado normal:** no se detectan condiciones de riesgo.
*  **Advertencia:** se detecta una condición anormal que requiere atención.
*  **Alerta:** se detectan condiciones compatibles con un posible incendio.

Cuando se genera una alerta, el sistema puede activar una **alarma sonora y visual** y enviar una notificación al usuario mediante la conexión IoT.

##  Tecnologías y componentes

El proyecto contempla la integración de diferentes elementos de hardware y software:

* **ESP32** como unidad de procesamiento y comunicación.
* **Sensores ambientales** para la detección de temperatura, humo, gases y/o llama.
* **Wi-Fi** para la comunicación con la plataforma IoT.
* **Plataforma IoT** para el almacenamiento y visualización de información.
* **Aplicación o interfaz de monitoreo** para consultar el estado del sistema.
* **Buzzer y LEDs** para generar alertas locales.

##  Áreas de aplicación

El sistema está pensado principalmente para viviendas y espacios interiores donde sea necesario realizar un monitoreo continuo de posibles condiciones de incendio.

Entre las áreas donde podría instalarse se encuentran:

* Cocina
* Sala
* Dormitorios
* Cuarto de servicio
* Pasillos
* Áreas donde existan equipos eléctricos

## Organización de la Wiki

Esta wiki contiene la documentación necesaria para comprender el desarrollo y funcionamiento del proyecto.

### 1. Introducción

Información general del proyecto, antecedentes, problemática, justificación y objetivos.

### 2. Análisis del problema

Descripción del problema que se busca solucionar, necesidades identificadas y alcance del sistema.

### 3. Requerimientos

Requerimientos funcionales y no funcionales del sistema, así como las restricciones y características esperadas.

### 4. Arquitectura del sistema

Descripción de la arquitectura general, comunicación entre dispositivos, sensores, servidor/plataforma IoT y aplicación.

### 5. Hardware

Información de los componentes utilizados, diagramas de conexión, sensores y microcontrolador.

### 6. Software

Descripción del código, estructura del programa, procesamiento de datos y comunicación con la plataforma IoT.

### 7. IoT y comunicación

Explicación del protocolo y mecanismo de comunicación utilizado para enviar los datos desde la vivienda hacia la plataforma de monitoreo.

### 8. Monitoreo y alertas

Funcionamiento del sistema de monitoreo, niveles de riesgo, generación de alertas y notificaciones.

### 9. Pruebas

Pruebas realizadas al hardware y software, escenarios de detección y resultados obtenidos.

### 10. Evidencias

Fotografías, capturas de pantalla, diagramas y evidencias del desarrollo del proyecto.

### 11. Equipo de trabajo

Integrantes del proyecto, roles y responsabilidades de cada participante.

### 12. Desarrollo del proyecto

Registro de avances, etapas de desarrollo y actividades realizadas.

### 13. Referencias

Fuentes bibliográficas, documentación técnica y recursos utilizados durante el desarrollo.


##  Importancia del sistema

La detección temprana de condiciones asociadas a un incendio puede ser fundamental para permitir una respuesta rápida. Por ello, la integración de tecnologías IoT permite complementar los sistemas tradicionales de detección mediante **monitoreo continuo, comunicación remota y generación de alertas**.

El proyecto busca demostrar cómo la integración de **sensores, sistemas embebidos y tecnologías IoT** puede utilizarse para desarrollar una solución de monitoreo orientada a la seguridad dentro de una vivienda.

> **Nota:** Este sistema se plantea como un proyecto académico y de prototipado. No debe considerarse un sustituto de detectores de humo, alarmas contra incendios o sistemas de seguridad certificados.
