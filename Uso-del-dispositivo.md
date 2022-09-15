Una vez construido el dispositivo para hacer uso del mismo se puede utilizar la interfaz grafica diseñada, sin embargo antes de esto se deben instalar las siguientes librerías:
* [PyQt5](https://pypi.org/project/PyQt5/)
* [OpenCV](https://github.com/opencv/opencv)
* [Pytorch](https://pytorch.org/)
* [Yolov5](https://github.com/ultralytics/yolov5)
* [Numpy](https://numpy.org/install/)
* [Pandas](https://pandas.pydata.org/getting_started.html)
* [Scikit-learn](https://github.com/scikit-learn/scikit-learn)
* [pytz](https://pypi.org/project/pytz/)

Una vez instaladas las librerías necesarias, se debe clonar este repositorio para tener el script de la interfaz grafica. Ademas se tiene que descargar el modelo entrenado de [Yolov5](https://drive.google.com/file/d/1euV4BvhVqb7AlNrPxmLPZ9IcMquyA6IM/view?usp=sharing).

# Partes de la interfaz
![imagen](https://user-images.githubusercontent.com/26783108/190048483-ebc13e2c-d693-48d7-aa15-8800a72b5b85.png)
1. Video de la Cámara Web 1 (Ojo)
1. Video de la Cámara Web 2 (Escena)
1. Botones de control para la conexión de cámaras e indicadores de la cantidad de frames por segundo que se están transmitiendo.
1. Control para activar el detector de pupila, la segmentación de pupila y el diámetro de la pupila.
1. Nombre del usuario, con el cual se guardará el reporte.
1. Control para la activación de la detección de marcadores ArUco.
1. Botones de control para el proceso de calibración, la detección del número de marcador ArUco y la colección de datos.
1. Botones de control para la finalización de la calibración y comenzar la predicción de mirada.

# Transmisión de Video 

Para empezar la transmisión de video de las cámaras web conectadas a la Raspberry Pi, esta debe estar conectada a la misma red WiFi que la computadora que correrá la interfaz grafica. Una vez que las cámaras web estén conectadas a la Raspberry Pi y esta este conectada a la misma red WiFi se deben seguir los siguientes pasos:
1. Iniciar la conexión SSH desde la Laptop `sudo ssh pi@192.168._._ _ _`
1. Iniciar la transmisión de video de la cámara 1, a través de la siguiente Pipeline de Gstreamer `gst-launch-1.0 v4l2src device=”/dev/video0” ! video/x-raw,width=640,height=480,framerate=30/1 ! jpegenc ! rtpjpegpay ! udpsink host=IP computadora port=5000`
1. Iniciar la transmisión de video de la cámara 2, a través de la siguiente Pipeline de Gstreamer `gst-launch-1.0 v4l2src device=”/dev/video0” ! video/x-raw,width=640,height=480,framerate=30/1 ! jpegenc ! rtpjpegpay ! udpsink host=IP computadora port=5002`
1. Iniciar el programa de la interfaz gráfica, en la computadora.
1. Iniciar la lectura y visualización de las imágenes transmitidas por la Raspberry Pi, a través de los botones de control de conexión de cámaras.

# Calibración del dispositivo
Una vez iniciada la visualización de las imágenes transmitidas para realizar la calibración del dispositivo para realizar la estimación de mirada se deben seguir los siguientes pasos:
1. Iniciar el detector de pupila y la segmentación de la pupila.

![imagen](https://user-images.githubusercontent.com/26783108/190051843-912d4601-a419-4828-bd35-706e5d953bb7.png)

2.Llenar el nombre de la persona que está utilizando el dispositivo.

![imagen](https://user-images.githubusercontent.com/26783108/190051966-050179bb-d1ef-4962-9fc5-afd54328c381.png)

3. Colocar los marcadores aruco en el área en el cual se quiere hacer la predicción de mirada.

![imagen](https://user-images.githubusercontent.com/26783108/190052011-c143c758-479b-47be-8745-b5f2abd568d0.png)

4. Iniciar la detección de los marcadores aruco.

![imagen](https://user-images.githubusercontent.com/26783108/190052045-ce6de4d8-d446-4fe2-99b4-6f7e69c65ece.png)

5. Iniciar el proceso de calibración.

![imagen](https://user-images.githubusercontent.com/26783108/190052063-1c98bc88-31e7-40bd-a733-4cf4ab922df7.png)

6. Indicar a la persona que debe mirar el centro de cada marcador y presionar el botón collect data para guardar los datos de posición del marcador y el centro de la pupila. Realizar este proceso según el número de marcadores aruco utilizados.

7. Finalizar el proceso de calibración cuando se tienen todos los datos.

![imagen](https://user-images.githubusercontent.com/26783108/190052139-fdee0551-6608-4dba-8a00-e07add8fe196.png)

8. Iniciar el proceso de estimación de mirada. 

![imagen](https://user-images.githubusercontent.com/26783108/190052412-d086f197-d572-47aa-af0a-531dacf526bb.png)

Al iniciar la estimación de mirada en la imagen que muestra la escena, se dibujara un punto azul que es la estimación realizada por el proyecto, ademas una vez iniciado el proyecto se generara un archivo de texto con la fecha, hora, posición de la mirada en el área de estimación y el diámetro de la pupila, calculados.

 
