Debido a que el proyecto utiliza el streaming de video a través de Gstreamer, la librería que realiza el procesamiento de imágenes (en este caso OpenCV) debe tener soporte para esta tarea. Para instalar esta libreria se deben seguir los siguientes pasos:
1. Clonar el repositorio de OpenCV (`git clone https://github.com/opencv/opencv.git`)
1. Abrir la carpeta del repositorio y crear la carpeta "build"
1. Ingresar a la carpeta build.
1. Construir OpenCV con la siguiente configuración `cmake -D CMAKE_BUILD_TYPE=RELEASE \ -D INSTALL_PYTHON_EXAMPLES=ON \ -D INSTALL_C_EXAMPLES=OFF \ -D OPENCV_ENA-BLE_NONFREE=ON \ -D OPENCV_EXTRA_MODULES_PATH="Direccion de opencv_contrib" \ -D PYTHON_EXECUTABLE=$(whichpython) \ -D BUILD_opencv_python2=OFF \ -D CMAKE_INSTALL_PRE-FIX=$(python -c “import sys; print(sys.prefix)”) \ -D PYTHON3_EXECUTA-BLE=$(which python) \ -D PYTHON3_INCLUDE_DIR=$(python -c “from distutils.sysconfig import get_python_inc; print(get_python_inc())”) \ -D PYTHON3_PACKAGES_PATH=$(python -c “from distutils.sysconfig import
get_python_lib; print(get_python_lib())”) \ -D WITH_GSTREAMER=ON \ -D
BUILD_EXAMPLES=ON`
1. Contruir el instalador de la version de OpenCV que soporta Gstreamer `sudo make -j$(nproc)`
1. Instalar la version construida `sudo make install` `sudo ldconfig`

![imagen](https://user-images.githubusercontent.com/26783108/190046263-f16b117b-9195-45ed-a4cc-340f3d83ecf5.png)


