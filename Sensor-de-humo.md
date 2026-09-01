# **Sensor MQ-135**

**¿Qué es?**

> El sensor MQ-135 es un sensor utilizado para detectar cambios en la calidad del aire y la presencia de determinados gases. En este proyecto se utilizará para monitorear la concentración de humo dentro de una vivienda y detectar posibles indicios de incendio.

**¿Cómo funciona?**

> El sensor detecta cambios en la concentración de sustancias presentes en el aire y genera una señal eléctrica que puede ser interpretada por el ESP32.

> Dentro del sistema, el sensor monitorea continuamente la concentración de humo. Los valores obtenidos son enviados al ESP32, que los adquiere y transmite hacia el equipo de monitoreo.

**Valores de referencia**

> * La concentración normal de humo se establece entre 10 y 100 ppm (partes por millón).

> * Cuando la concentración de humo alcanza o supera los 300 ppm, se considera un posible indicio de incendio.

**¿Cómo se implementaría?**

> 1. El sensor MQ-135 se conectará al módulo ESP32. El sensor realizará el monitoreo de la concentración de humo presente en el ambiente.

> 2. El ESP32 se encargará de adquirir la información proporcionada por el sensor y transmitirla hacia el equipo de monitoreo.

**Entrada**

> La entrada del sensor corresponde al aire del ambiente, en el cual se encuentran las sustancias y gases que serán detectados.

**Salida**

> La salida del sensor es una señal eléctrica que representa los cambios detectados en el ambiente. Esta información puede ser leída por el ESP32 para obtener los valores correspondientes a la concentración detectada.

**Funciones y comandos utilizados**

- `analogRead()`: permite realizar la lectura de una señal analógica proveniente del sensor.
- `digitalRead()`: permite realizar la lectura de una señal digital del módulo.
- `pinMode()`: permite configurar el pin del ESP32 como entrada.
- `Serial.begin()`: inicia la comunicación serial.
- `Serial.println()`: permite mostrar los valores obtenidos por el sensor.
- `if`: permite comparar los valores obtenidos con los límites definidos.

**Características**

> - Detecta determinados gases presentes en el aire.
> - Permite detectar cambios en la calidad del aire.
> - Permite monitorear la concentración de humo.
> - Cuenta con salida analógica.
> - Puede contar con salida digital.
> - Puede conectarse al ESP32.
> - Requiere un periodo de calentamiento para obtener lecturas más estables.
> - La concentración normal de humo establecida para el sistema es de 10 a 100 ppm.
> - Una concentración igual o superior a 300 ppm se considera un posible indicio de incendio.

**Función dentro del proyecto**

> El sensor MQ-135 tiene como función monitorear la concentración de humo dentro de la vivienda. La información obtenida será adquirida por el ESP32 y transmitida hacia el equipo de monitoreo para identificar condiciones normales o posibles indicios de incendio.

<img width="709" height="401" alt="Imagen1" src="https://github.com/user-attachments/assets/ac54b2dd-b235-49e1-b2c7-1657b883e7ef" />