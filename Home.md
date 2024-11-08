#  Workshop #5 - Two levels controller - IoT Ecosystem

**Juan Manuel Parrado Gómez y Juanita Sarmiento Cortés**

En este taller se diseñó e implementó un prototipo de controlador de dos capas para la monitorización de temperatura y control de actuadores. Además, se desplegó un tablero en tiempo real para mostrar datos actuales e históricos, asegurando la supervisión remota del sistema a través de ThingSpeak. Como complemento, se desarrolló un video de demostración.

# Definiciones iniciales

Antes de iniciar este taller, fue necesario investigar y comprender a fondo varios elementos clave del proyecto que inicialmente desconocíamos. Entre estos se encuentran:
1. **Thingspeak**: Una plataforma en la nube que permite recolectar, almacenar, visualizar y analizar datos en tiempo real provenientes de sensores y dispositivos IoT. Actúa como un puente entre el mundo físico (nuestros sensores) y el digital (la nube), facilitando la gestión y el análisis de los datos.

2. **Comunicación I2C**: Un protocolo de comunicación serial que permite la interconexión de múltiples dispositivos en un mismo bus. Es ampliamente utilizado en sistemas embebidos debido a su simplicidad y bajo consumo de recursos. En nuestro proyecto, se empleó para conectar el microcontrolador con los sensores de temperatura.

3. **ESP 32 Wifi**: Un microcontrolador de bajo costo y bajo consumo que integra conectividad Wi-Fi. Gracias al ESP32, nuestro prototipo puede conectarse a internet y enviar los datos recolectados por los sensores a la plataforma ThingSpeak.

# Diagrama de actividades

El siguiente diagrama de actividades detalla el proceso de monitoreo y control de temperatura implementado en este proyecto. El sistema inicia con la lectura de datos de temperatura desde un sensor LM 35 conectado a un Arduino UNO. Estos datos son transmitidos a través de una comunicación I2C, por los pines SCL y SDA hasta el ESP32 Wifi, el cual compara el valor obtenido con un umbral establecido de 30°C. Si la temperatura excede el umbral, se activa un actuador (un LED rojo en este caso) y se envía una alerta a la plataforma IoT ThingSpeak. La plataforma ThingSpeak, a su vez, visualiza los datos en tiempo real, permitiendo el seguimiento hisotrico de temperatura.

![Blank diagram](https://github.com/user-attachments/assets/83865a9a-18a6-41e2-901c-c2cce3ac83ec)

# Documentación de código

Para implementar la comunicación entre el maestro y el esclavo, se utilizó el entorno de desarrollo Arduino IDE. Se crearon dos archivos de código: uno para el esclavo, que se encarga de leer los datos del sensor, y otro para el maestro, que solicita y procesa los datos.
El esclavo utiliza el protocolo I2C, a través de la librería Wire.h, para comunicarse con el maestro. La dirección I2C del esclavo se establece en 0x04. El sensor de temperatura se conecta al pin analógico A0. Al recibir una solicitud del maestro, el esclavo realiza una conversión analógico-digital del valor leído del sensor, lo escala a un rango de voltaje y posteriormente lo convierte a una temperatura en grados Celsius. El valor de la temperatura se envía al maestro como respuesta a la solicitud.

![image](https://github.com/user-attachments/assets/ddcb98c0-bd99-4856-bcc4-9dcd76645b13)

El archivo del maestro, importa 3 librerías para la comunicación serial, la conexión a Wifi y la realización de peticiones HTTP a ThingSpeak. Posterior a esto se definieron las credenciales Wifi y la clave de acceso para enviar datos a un canal de ThingSpeaky se estableció el pin 17 como salida para controlar el LED. Y el ESP32 intenta conectarse a la red WiFi especificada.

En el bucle principal, se le solicita un byte del esclavo I2C con dirección 0x04. Lee el valor recibido del esclavo y lo almacena en la variable temperatura. Si la temperatura supera los 30°C, enciende el LED o si la temperatura es menor o igual a 30°C, apaga el LED.

Se Construye la URL para enviar datos a ThingSpeak, incluyendo la API Key y el valor de la temperatura, para esto se crea un objeto para realizar peticiones HTTP. Posteriormente, inicia la petición GET a la URL de ThingSpeak y almacena el código de respuesta de la petición HTTP. Si la petición se realizó con éxito, indica que los datos se enviaron a ThingSpeak y finalmente, se cierra la conexión HTTP.

![image](https://github.com/user-attachments/assets/fcf74f44-7ef7-42ee-b38a-a702c8a2af5d)


# Creación de la interfaz de usuario

Para la visualización de los datos, se creó un canal en ThingSpeak. A través de la interfaz de usuario, se establecieron las características del canal, como su nombre, descripción y el campo necesario para almacenar la variable medida. Acceda al canal a través del siguiente enlace: [https://thingspeak.mathworks.com/channels/2724503](https://thingspeak.mathworks.com/channels/2724503).

![image](https://github.com/user-attachments/assets/41b63940-ec48-4390-a68c-94e851d8c43f)

Se añadieron dos widgets al canal: un indicador numérico (Numeric Display) para mostrar la temperatura actual y un indicador de lámpara (Lamp Indicator) para visualizar alertas cuando la temperatura superara los 30°C. Ambos widgets fueron configurados para utilizar el campo 1, donde se almacenan los valores de temperatura.

![image](https://github.com/user-attachments/assets/9ab7900d-746a-4edc-8b04-e4e4bebcdc53)


# Montaje físico

Se realizó el montaje físico del circuito, conectando los componentes de acuerdo con el el código previamente realizado. La comunicación entre el ESP32 (maestro) y el Arduino UNO (esclavo) se estableció mediante el protocolo I2C, utilizando los pines SDA y SCL de cada uno respectivamente. El ESP32, además de controlar el sistema, suministró la alimentación a todos los componentes a través de la protoboard. El positivo del LED fue conectado al pin de salida digital 17 del ESP32y el negativo a tierra. El sensor LM35 fue conectado a 5v, al pin analógico A0 del Arduino y a tierra.

![image](https://github.com/user-attachments/assets/bb210d7b-e40e-4db0-957e-68475b86a6bd)


# Resultados

En las pruebas, se identificó la necesidad de modificar las credenciales de Wi-Fi del ESP32 de manera dinámica para adaptarse a diferentes entornos de red. Esto fue necesario debido a limitaciones de compatibilidad al utilizar dispositivos Apple. Finalmente, se optó por utilizar un dispositivo Android para establecer una conexión estable.

Inicialmente, se experimentaron dificultades para transmitir los datos al canal, lo que se evidenció en un historial de datos vacío. Tras una revisión detallada del código y la configuración de ThingSpeak, se logró solucionar el problema y se comenzó a visualizar la información en tiempo real.

En la primera imagen se puede evidenciar la interfaz gráfica en funcionamiento, se observa el historial de los datos, junto con el dato actual y el led indicando que para este caso la temperatura es mayor a los 30°c, ya que se había realizado el proceso de colocar los dedos sobre el sensor LM35 para que se aumentara la temperatura.
 
![WhatsApp Image 2024-11-06 at 1 20 21 PM](https://github.com/user-attachments/assets/70af66aa-45a5-4161-98a6-e86d3c9bde4c)

En la segunda imagen se observa una disminución de la temperatura a 23°C, lo cual es consecuencia de haber retirado los dedos del sensor de temperatura, provocando una reducción en la temperatura medida, además el indicador de la lámpara se encontraba apagado.

![WhatsApp Image 2024-11-06 at 1 34 07 PM](https://github.com/user-attachments/assets/537f00be-ab8c-4051-8961-9232311254a1)


# Referencias

Las fuentes de información utilizadas fueron:
* Guerra (2022). Comunicación I2C con Arduino lo mejor de dos mundos. Programar Facil. Tomado de: https://programarfacil.com/blog/arduino-blog/comunicacion-i2c-con-arduino/
* TodoMaker (2022). ESP32 + THINGSPEAK💻: ENVIO DE DATOS📈. Tomado de: https://www.youtube.com/watch?v=CvzkFdr93q4
* Datasheet ESP 32 Wifi
* Datasheet Arduino UNO
* Datasheet LM35

