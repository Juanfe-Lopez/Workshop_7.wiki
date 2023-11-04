Para diseñar la comunicación y funcionamiento de los microcontroladores se utilizó la plataforma web TinkerCad, una herramienta de simulación que permite crear y probar circuitos electrónicos de manera virtual. Es una herramienta valiosa para el diseño y prototipado rápido, especialmente en etapas iniciales de desarrollo, ya que permite identificar posibles problemas antes de implementar el sistema en hardware real.

# Simulación de recepción y acondicionamiento de la señal del sensor
Lo primero que se realizó fue la conexión del sensor de temperatura a un microcontrolador Arduino Uno. En TinkerCad, se utilizó el sensor TMP36, un dispositivo que mide la temperatura en grados Celsius y produce una señal analógica proporcional a la temperatura. La conexión se hizo a la entrada analógica del Arduino (A1), siguiendo las pautas del datasheet. [3] Para el acondicionamiento de la señal, se consultó un tutorial en línea [4 ]que proporcionó información sobre cómo conectar el sensor y obtener lecturas precisas.
La conexión física fue la siguiente:
![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/fd788e1b-a550-4a73-884e-fdaeb65c697c)
 y el código para recibir y acondicionar  la señal es el siguiente, donde se recibe el valor desde la entrada analógica y se acondiciona con operaciones aritméticas:
![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/ef972842-0137-4a3c-ac92-536ee84a2804)

# Comunicación I2C entre arduinos
Una vez tenemos la señal que queremos enviar al Arduino maestro, procedemos a realizar la comunicación I2C entre los dos Arduinos. Para las conexiones físicas, seguimos las pautas estándar para la conexión I2C entre dos dispositivos, que implica la conexión de las líneas SDA y SCL entre los dispositivos.[1]


Se realizó la conexión de la siguiente manera:
![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/5edc35a0-f340-4e8c-b5c8-1f3bc264607c)

Una vez conectados se hizo el código para enviar y recibir los datos. En el arduino esclavo se utilizó el siguiente código, donde inicializamos la conexión y utilizamos la función “sendData” que envía los datos cuando el maestro los solicite:
![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/97e5962e-4455-48fa-87c1-42bf072addbc)

Y para el arduino maestro solicitamos datos del esclavo y los imprimimos en el monitor serial :
![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/52f518a9-0ee8-437e-a9d0-6520537eda49)

Donde a través del serial Output del arduino maestro se determinó que la conexión fue exitosa.
![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/0b10fcf7-0e9c-44df-baee-66a8c5d23e00)

# Agregar alerta en Arduino maestro
Finalmente, en la simulación conectamos un LED a una de las entradas digitales del arduino maestro para alertar cuando la temperatura supere los 30 grados centígrados, y agregamos en el código la validación.
La conexión quedaría de la siguiente forma:
![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/a03e8501-52be-443d-b8a9-4956751ecde7)

y el código de la siguiente forma, donde agregamos el pin del LED y a través de un  condicional determinamos si el valor superó el rango :
![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/950670ad-6fce-40e5-92a5-b0330e5c24bd)

Hasta ahí se realizó la simulación debido a las limitaciones de Tinkercad, el cual no permite la simulación de un módulo Wi-Fi, por lo cual no se pudo simular la conexión con ThingSpeak.



