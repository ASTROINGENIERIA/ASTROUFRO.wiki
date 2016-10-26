# Contexto de Instalación
* Ubuntu 16.04 LTS
* Paquetes necesarios: git 
* Se necesitan 50 Gbytes de disco disponibles

# Procedimiento
1. Creación de Directorios
 * Todos el procedimiento se realizará en el subdirectorio `~/software/yocto`
 * En `~/software/yocto` se crea un subdirectorio `builds` en donde se guardarán las diferentes imágenes generadas. En el caso de la imagen para el Raspberry Pi 2, crearemos dentro de `imagenes` el subdirectorio `srd` para la imagen correspondiente a una tarjeta sd: `$ mkdir -p ~/software/yocto/builds/sdr`
 * FInalmente creamos el subdirectorio en donde se guardarán todos los paquetes bajados desde Internet, necesarios  para generar el build:  `$ mkdir ~/software/yocto/downloads`

