# Materiales
Para realizar la construcción del dispositivo propuesto se necesitan los siguientes materiales:
* [IMILAB Webcam (Xiaomi)](https://www.amazon.es/IMILAB-tr%C3%ADpode-micr%C3%B3fono-Notebook-Compatible/dp/B088JRHTTZ)
* [C270 Webcam (Logitech)](https://www.amazon.es/Logitech-C270-HD-Webcam-Negro/dp/B01BGBJ8Y0/ref=sr_1_1?__mk_es_ES=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=3T2G2C5WB0A&keywords=logitech+c270&qid=1662520713&s=electronics&sprefix=logitech+c270%2Celectronics%2C306&sr=1-1)
* [Raspberry Pi](https://www.amazon.es/Pibow-Coup%C3%A9-Raspberry-Pi-Red/dp/B07BN4Q368/ref=sr_1_5?keywords=raspberry+pi+3+b%2B&qid=1662520802&refinements=p_72%3A831280031&rnid=831271031&s=electronics&sprefix=raspberry+pi+3+b%2Celectronics%2C262&sr=1-5)
* 1 Led infrarrojo
* 1 Resistencia de 330[Ohms]
* Placa perforada
* Cable USB
* Varilla de 2[mm] de diametro de espesor y 15[cm] de largo
* Memoria SD
* Piezas de montura impresas en 3D

# Impresión 3D de la montura
Para realizar la impresión de las piezas en 3D en el mismo repositorio se tiene una carpeta con todos los [archivos en STL](https://github.com/Mkchom/EyeTracker_usingYolov5/tree/main/STLFiles) para la impresión en cualquier impresora 3D.

![imagen](https://user-images.githubusercontent.com/26783108/188782004-608efeef-2de8-4438-a05a-283fe5162b5a.png)

Configuraciones recomendadas para la impresión de las piezas:
* Relleno de al menos 20%
* Temperatura del extrusor en 200[C]
* Temperatura de la cama en 60[C]
* Velocidad 60[mm/s]
* Soportes en 45 grados

# Preparación cámaras web
Para la utilización de las cámaras web en este proyecto solo se necesitan la PCB de cada una, razón por la cual cada una se debe quitar todos los tornillos y sacar las PCB's de cada una.
A la cámara IMILAB se le debe quitar el filtro de luz infrarroja, este filtro se encuentra dentro el lente que protege el sensor de la cámara web. El filtro infrarrojo es la pequeña lamina delgada que se observa en la siguiente imagen.

![imagen](https://user-images.githubusercontent.com/26783108/188783029-310fa29e-4477-421f-b80d-6851ecca2707.png)

Para retirar el filtro infrarrojo, se debe usar una pinza o la punta de un estilete y con mucho cuidado se debe mover la pequeña lamina del lente, evitando movimientos bruscos que puedan romper el filtro.

Una vez retirado el filtro, en su lugar se debe colocar un filtro de luz visible. Se puede utilizar película de 35mm revelada como filtro de luz visible y una vez colocado el filtro de luz visible, se debe atornillar el lente a su lugar.

![imagen](https://user-images.githubusercontent.com/26783108/188783902-7147d579-afc2-4fb6-9f26-5388b420092c.png)

# Ensamblaje
Una vez se tiene todas las piezas impresas en 3D, los PCB's de las cámaras web y la se haya retirado el filtro de luz infrarroja se debe en ensamblar el dispositivo de la siguiente manera.
1. Cortar 7[cm] de la varilla de 2[mm] e incrustarla en el orificio derecho o izquierdo del soporte de la cabeza.
1. Insertar la varilla en un costado de la montura y el otro extremo en el soporte de la cámara del ojo.
1. En la placa perforada, conectar en serie la resistencia de 330[Ohm], el diodo infrarrojo y el cable USB(cables rojo y blanco).
1. Colocar las cámaras web (escena y ojo) en los soportes impresos.
1. hacer pasar los cables por los orificios del costado de la montura impresa.

# Configuración de la Raspberry Pi
La Raspberry Pi es una parte importante del proyecto debido a que cumple el rol de transmisor de video, de las cámaras en el dispositivo. Para que la Raspberry Pi pueda funcionar con el proyecto se deben realizar los siguientes pasos:
1. Descargar e instalar el [sistema operativo](https://www.raspberrypi.com/software/) en una tarjeta SD, se recomienda instalar la versión Buster.
1. Iniciar la Raspberry Pi y activar la conexión a través de SSH (`sudo systemctl enable ssh`).
1. Identificar la IP de la Raspberry Pi.
1. Instalar Gstreamer y sus dependencias.
* `sudo apt-get install libgstreamer1.0–0 gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly
gstreamer1.0-libav gstreamer1.0-doc gstreamer1.0-tools gstreamer1.0-x gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-gtk3 gstreamer1.0-qt5 gstreamer1.0-pulseaudio`
* `sudo apt install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev`
* `sudo apt install gstreamer1.0-tools`

