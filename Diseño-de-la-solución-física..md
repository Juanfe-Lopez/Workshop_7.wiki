Para pasar de la simulación a la solución física se tuvieron que realizar algunos cambios, debido a que no se utilizaron los mismos componentes que en la simulación. Los cambios fueron: el uso de un LM35 en lugar del TMP36 y usar un ESP32 en lugar del arduino maestro. El proceso que se realizó fue el siguiente:

# Recepción y acondicionamiento de la señal del LM35

En el modelo físico, se empleó un sensor LM35 para medir la temperatura. Este sensor proporciona una señal analógica que representa la temperatura en grados Celsius. Para realizar la conexión, se consultó el datasheet del LM35 para garantizar la correcta configuración y el acondicionamiento de la señal, que resultó ser similar a la simulación [5].

![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/af010531-b447-49ac-809a-d12d1a10a6e3)


Para la programación, se utilizó el entorno de desarrollo Arduino IDE. Se siguieron las pautas de un tutorial en línea [6] para realizar las modificaciones necesarias en el código y asegurar la precisión de las lecturas.


![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/8a41c246-cad3-4e26-9e9b-385b602fc677)



Cómo estamos trabajando con componentes reales, tuvimos que comparar la temperatura actual del ambiente con la cual nos estaba mostrando el sensor. Dándonos un valor muy similar:


![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/df2438d3-f6cd-4faf-9cb7-236dca0fabda)




Temperatura sacada del monitor serial:

![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/3fa551e8-3a69-43be-8a61-7123d2468ff3)




# Conexión I2C entre Arduino y ESP32

Uno de los cambios más significativos fue la sustitución del Arduino maestro por un ESP32. Esta elección se debió a su módulo Wi-Fi integrado, que permite una conectividad más versátil y la capacidad de enviar datos por Wi-Fi. Las conexiones físicas se realizaron siguiendo el esquema de conexión estándar para la comunicación I2C entre dos dispositivos [1].

La conexión fue muy similar a la simulación.

![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/7a8cb53f-83c5-4b5d-a9c5-694cf7b30d91)


Para poder enviar y recibir los códigos se hicieron cambios con el arduino IDE.
En el arduino esclavo el código utilizado fue el siguiente:

![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/f6aabdd5-ff82-4486-aee2-83144c2ef558)


Y en la placa ESP32 la cual tiene el rol de maestro, el código utilizado fue:

![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/b7dc66d4-ca04-4ef4-9037-d495684e9c9b)


Dándonos como salida en el monitor sería la misma señal que recibe el arduino. Estos códigos son muy similares a los usados en la simulación por lo que se omite su explicación


# Agregar alerta en placa maestra

Ahora que estamos recibiendo una variable float en el ESP32 que representa la temperatura, podemos agregar una validación para alertar cuando esta variable supere el valor de 30 grados centígrados. Para esto conectamos un LED a una de las salidas digitales de la placa, y cambiamos el código para que se encienda una vez se superen los 30 grados.


![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/bc089b9b-cf4e-41f8-88af-07fc66790413)

![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/8d13c135-589a-4149-bec1-facd5ccdad5b)


Y en el código se agregó la siguiente validación:

![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/9e4b0587-f211-4bb7-8be8-34bcc23cea60)


Para comprobar esto, se cambió el valor de 30 a 20 en el código y se calentó el sensor LM35 rodeándolo con los dedos. Esto resultó en que el LED se encendiera correctamente una vez que la temperatura superó el rango definido.


# Conexión con ThingSpeak

Lo primero que se realizó fue crear el canal en la plataforma de ThingSpeak. En thingspeak agregamos los widgets que nos permiten monitorear la temperatura de forma correcta. El layout final del ThingSpeak fue el siguiente (los valores que se muestran en la imagen son debido a fallas en el sensor, que ocurrieron posteriormente a la grabación del vídeo):

![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/f49039ad-46b5-4832-9fab-284da8b0aeb3)


Una vez hecho esto, se siguió un tutorial en línea [7] para realizar las modificaciones en el código del ESP32 y habilitar la conexión con ThingSpeak. Se descargaron las bibliotecas necesarias y se configuraron las credenciales de ThingSpeak en el código del ESP32, que quedó de la siguiente manera:


![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/b0471d25-bb5e-4050-b096-c837ae580205)
![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/bde30750-8bbd-4400-a329-cc8a28c8b63b)





Lo cual, al probarlo nos realizó una conexión exitosa y nos permitió observar la temperatura en tiempo real.

![image](https://github.com/Juanfe-Lopez/Workshop_7/assets/63369671/89074255-f96e-4b33-af49-b86cb627ef51)
