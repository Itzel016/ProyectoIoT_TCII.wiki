# Sistema IoT para la Detección de Incendios en el Interior de una Vivienda

##  Descripción del proyecto

El Sistema IoT para la Detección de Incendios en el Interior de una Vivienda es un prototipo orientado al monitoreo continuo de las condiciones ambientales de una vivienda y a la detección temprana de posibles situaciones de incendio. El sistema integra un ESP32 como unidad principal de procesamiento, junto con un BME680 para medir temperatura, humedad, presión y calidad del aire, un MQ-2 para la detección de humo y determinados gases, y un sensor de llama KY-026 para identificar la presencia de fuego. Además, se incorpora un módulo GPS NEO-6M para obtener la ubicación geográfica asociada al sistema.

Los datos obtenidos por los sensores son procesados por el ESP32 y transmitidos mediante Wi-Fi hacia un servidor, utilizando tecnologías de comunicación orientadas a IoT. La información será almacenada y gestionada mediante una base de datos, mientras que una aplicación web desarrollada con HTML, CSS y JavaScript permitirá visualizar en tiempo real las variables monitoreadas, el estado de los sensores, el nivel de riesgo y el historial de eventos. En caso de detectar condiciones anormales, el sistema activará alertas locales mediante un buzzer y LEDs, además de notificar el evento en la interfaz web.

El propósito del proyecto es desarrollar una solución de bajo costo, funcional y escalable, que permita demostrar la aplicación de tecnologías IoT en la prevención y monitoreo de incendios dentro de una vivienda, integrando sensores, procesamiento de datos, comunicación inalámbrica, almacenamiento, visualización web y generación de alertas.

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
