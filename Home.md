# Sistema IoT para la Detección de Incendios en el Interior de una Vivienda

##  Descripción del proyecto

El Sistema IoT para la Detección de Incendios en el Interior de una Vivienda es un prototipo orientado al monitoreo continuo de las condiciones ambientales de una vivienda y a la detección temprana de posibles situaciones de incendio. El sistema integra un ESP32 como unidad principal de procesamiento, junto con un BME680 para medir temperatura, humedad, presión y calidad del aire, un MQ-2 para la detección de humo y determinados gases, y un sensor de llama KY-026 para identificar la presencia de fuego. Además, se incorpora un módulo GPS NEO-6M para obtener la ubicación geográfica asociada al sistema.

Los datos obtenidos por los sensores son procesados por el ESP32 y transmitidos mediante Wi-Fi utilizando el protocolo MQTT (Message Queuing Telemetry Transport), el cual permite establecer una comunicación ligera y eficiente entre el dispositivo IoT y el servidor mediante un modelo de publicación y suscripción (publish/subscribe). El ESP32 publicará las lecturas de los sensores en diferentes topics MQTT, mientras que el servidor se suscribirá a dichos topics para recibir, procesar y almacenar la información. De esta manera, se facilita la comunicación en tiempo real entre el sistema físico y la aplicación web.

La información recibida mediante MQTT será gestionada por un servidor desarrollado con Spring Boot y almacenada en una base de datos MySQL para conservar el historial de mediciones y eventos. A su vez, una aplicación web desarrollada con HTML, CSS y JavaScript permitirá visualizar en tiempo real las variables monitoreadas, el estado de los sensores, la ubicación mediante GPS, el nivel de riesgo y el historial de eventos. En caso de detectar condiciones anormales, el sistema activará alertas locales mediante un buzzer y LEDs, además de reflejar el evento en la interfaz web.

## Organización de la Wiki

Esta wiki contiene la documentación necesaria para comprender el análisis, diseño, desarrollo, implementación y funcionamiento del **Sistema IoT para la Detección de Incendios en el Interior de una Vivienda**. La información se encuentra organizada en diferentes secciones para facilitar la consulta de cada componente del proyecto.

### 1. [[Introducción](https://chatgpt.com/c/Introduccion)](./Introduccion)

Información general del proyecto, antecedentes, problemática, justificación, objetivo general y objetivos específicos.

### 2. [[Análisis del problema](https://chatgpt.com/c/Analisis-del-problema)](./Analisis-del-problema)

Descripción de la problemática que se busca solucionar, necesidades identificadas, usuarios involucrados, alcance y limitaciones del sistema.

### 3. [[Requerimientos](https://chatgpt.com/c/Requerimientos)](./Requerimientos)

Definición de los requerimientos funcionales y no funcionales, restricciones, características y condiciones que debe cumplir el sistema.

### 4. [[Arquitectura del sistema](https://chatgpt.com/c/Arquitectura-del-sistema)](./Arquitectura-del-sistema)

Descripción de la arquitectura general del sistema, componentes que lo conforman, flujo de información y comunicación entre sensores, ESP32, servidor, base de datos y aplicación web.

### 5. [[Hardware](https://chatgpt.com/c/Hardware)](./Hardware)

Documentación de los componentes físicos utilizados en el prototipo, incluyendo **ESP32, BME680, MQ-2, KY-026, GPS NEO-6M, buzzer, LEDs, LCD 16x2**, conexiones y diagramas de circuitos.

### 6. [[Software](https://chatgpt.com/c/Software)](./Software)

Descripción del software utilizado para el desarrollo del proyecto, estructura del código del ESP32, procesamiento de datos, backend, base de datos y aplicación web.

### 7. [[IoT y comunicación](https://chatgpt.com/c/IoT-y-comunicacion)](./IoT-y-comunicacion)

Explicación de la comunicación IoT mediante **Wi-Fi y MQTT**, incluyendo el funcionamiento del broker MQTT, publicación y suscripción de mensajes, definición de *topics* y flujo de datos entre el ESP32 y el servidor.

### 8. [[Monitoreo y alertas](https://chatgpt.com/c/Monitoreo-y-alertas)](./Monitoreo-y-alertas)

Descripción del sistema de monitoreo, variables supervisadas, niveles de riesgo, generación de alertas locales mediante buzzer y LEDs, así como la visualización de eventos en la aplicación web.

### 9. [[Pruebas](https://chatgpt.com/c/Pruebas)](./Pruebas)

Documentación de las pruebas realizadas al hardware y software, pruebas de comunicación MQTT, funcionamiento de los sensores, detección de condiciones de riesgo y resultados obtenidos.

### 10. [[Evidencias](https://chatgpt.com/c/Evidencias)](./Evidencias)

Recopilación de fotografías, capturas de pantalla, diagramas, pruebas de funcionamiento y demás evidencias obtenidas durante el desarrollo del proyecto.

### 11. [[Equipo de trabajo](https://chatgpt.com/c/Equipo-de-trabajo)](./Equipo-de-trabajo)

Información de los integrantes del proyecto, roles asignados, responsabilidades y actividades realizadas por cada participante.

### 12. [[Desarrollo del proyecto](https://chatgpt.com/c/Desarrollo-del-proyecto)](./Desarrollo-del-proyecto)

Registro de las etapas de desarrollo, avances, actividades realizadas, implementación de componentes y evolución del sistema.

### 13. [[Referencias](https://chatgpt.com/c/Referencias)](./Referencias)

Fuentes bibliográficas, documentación técnica, artículos, manuales y recursos consultados durante el desarrollo del proyecto.

---

### Estructura general del proyecto

```text
                         SISTEMA IoT DE DETECCIÓN DE INCENDIOS
                                      │
                    ┌─────────────────┴─────────────────┐
                    │                                   │
                 HARDWARE                            SOFTWARE
                    │                                   │
          ┌─────────┼─────────┐                 ┌───────┼────────┐
          │         │         │                 │       │        │
        ESP32    Sensores    GPS             MQTT   Backend   Aplicación
          │         │         │                 │       │       Web
          │         │         │                 │       │        │
          └─────────┴─────────┴───────┐         │       │        │
                                      │         │       │        │
                                    Wi-Fi ───► MQTT ──► Spring ─► HTML
                                               Broker    Boot    CSS
                                                          │      JS
                                                          │
                                                       MySQL
```

### Flujo general de información

```text
Sensores
   │
   ▼
ESP32
   │
   │ Wi-Fi
   ▼
Broker MQTT
   │
   │ Mensajes MQTT
   ▼
Servidor / Backend
   │
   ├──────────────► MySQL
   │
   ▼
Aplicación Web
   │
   ▼
Monitoreo y Alertas
```

Cada sección de esta Wiki contiene información detallada, diagramas, configuraciones, procedimientos, resultados y evidencias correspondientes a cada etapa del proyecto.


##  Importancia del sistema

La detección temprana de condiciones asociadas a un incendio puede ser fundamental para permitir una respuesta rápida. Por ello, la integración de tecnologías IoT permite complementar los sistemas tradicionales de detección mediante **monitoreo continuo, comunicación remota y generación de alertas**.

El proyecto busca demostrar cómo la integración de **sensores, sistemas embebidos y tecnologías IoT** puede utilizarse para desarrollar una solución de monitoreo orientada a la seguridad dentro de una vivienda.

> **Nota:** Este sistema se plantea como un proyecto académico y de prototipado. No debe considerarse un sustituto de detectores de humo, alarmas contra incendios o sistemas de seguridad certificados.
