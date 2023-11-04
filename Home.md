# Integrantes

* Juan Esteban Arcila
* Juan Felipe López

# Introducción

El presente reporte contiene el proceso de diseño para el prototipo de un sistema de control de temperatura que funcione con una comunicación I2C, un protocolo de comunicación ampliamente utilizado en electrónica, I2C (Inter-Integrated Circuit) es un protocolo de comunicación serial que permite la transferencia de datos entre dispositivos a través de dos líneas: una para datos (SDA) y otra para reloj (SCL). Esta comunicación se basa en el concepto de esclavo y maestro, donde un maestro controla uno o varios dispositivos esclavos[1]. El microcontrolador esclavo recibe la señal de un sensor de temperatura analógico y la condiciona para posteriormente enviarla al maestro, quien la recibe y alerta cuando la temperatura ha superado los 30 grados centígrados. Adicionalmente, envía la información de la temperatura a un canal en ThingSpeak, una plataforma de Internet de las cosas (IoT) que permite recopilar y visualizar datos en tiempo real. ThingSpeak es una plataforma en línea que facilita la recopilación, análisis y visualización de datos de sensores en tiempo real. Permite la creación de canales personalizados para almacenar y compartir datos generados por dispositivos IoT, sensores y sistemas embebidos [2].

