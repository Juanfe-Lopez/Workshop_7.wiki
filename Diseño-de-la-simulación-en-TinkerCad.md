Para diseñar la comunicación y funcionamiento de los microcontroladores se utilizó la plataforma web TinkerCad, una herramienta de simulación que permite crear y probar circuitos electrónicos de manera virtual. Es una herramienta valiosa para el diseño y prototipado rápido, especialmente en etapas iniciales de desarrollo, ya que permite identificar posibles problemas antes de implementar el sistema en hardware real.

# Simulación de recepción y acondicionamiento de la señal del sensor
Lo primero que se realizó fue la conexión del sensor de temperatura a un microcontrolador Arduino Uno. En TinkerCad, se utilizó el sensor TMP36, un dispositivo que mide la temperatura en grados Celsius y produce una señal analógica proporcional a la temperatura. La conexión se hizo a la entrada analógica del Arduino (A1), siguiendo las pautas del datasheet. [3] Para el acondicionamiento de la señal, se consultó un tutorial en línea [4 ]que proporcionó información sobre cómo conectar el sensor y obtener lecturas precisas.
La conexión física fue la siguiente:
![](https://lh7-us.googleusercontent.com/UmhsbNfVuiPTuZKKCzPrSIgOUtcEJTqC9lz30LzxBS-4E86zk9cHm5KfNwCLhPMc1K-_meynnGDU0eucgpH4Jxg5ZSzUPiaGBpWJS-wh20ie4DBISw_-4-TKZ0_KkLIZ3rVClB874lXRzunlQX7ITF4)
 y el código para recibir y acondicionar  la señal es el siguiente, donde se recibe el valor desde la entrada analógica y se acondiciona con operaciones aritméticas:
![](https://lh7-us.googleusercontent.com/RLfVt7991USOJJJjit4g8qGR214hvJbzXRBhbGQTMN_ed9rRHN-Nw6_jpF7aHdeX4_7EQXlvJEpNOrJnrhmIlY2fo294cFg_Bg3XhhztLyiLUdV49Hk7ya2KDL9jS97qvwxIVsfDamttP-th9ThbRLw)


