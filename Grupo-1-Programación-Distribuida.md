# Integrantes
* Eduardo Queupumil
* Sebastian Diez
# Imagen Yocto para el Raspberry Pi
Se realizo la instalación de un sistema básico para una raspberrypi3 con la rama de poky-sumo(ultima versión disponible) a través del sistema operativo Debían.

### Requerimientos de la maquina host
- Debian 9.0 Stretch.
- Equipo que soporte en.US-UTF8.
- Paquetes necesarios: git 1.7.8(mínimo), gawk, tar1.24 ,python 2.7.3(mínimo, pero no 3.x por que no es soportado), sudo.
- 50 Gb de espacio disponible en el disco.  

### Procedimiento

1. Creación de Directorios
- Ejecutamos el siguiente  comando, el cual descarga los paquetes de Yocto Project con el que trabajaremos para la creación de la imagen  que quemaremos.
```
 $ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib \
     build-essential chrpath socat libsdl1.2-dev xterm
```
-  Clonamos los repositorios  con los que trabajaremos para la creación de la imagen

`~# git clone -b sumo git://git.yoctoproject.org/poky.git poky-sumo`

- Y agregamos las dependencias que ocuparemos
```
~$ cd poky-sumo
~/poky-sumo$ git clone -b sumo git://git.openembedded.org/meta-openembedded
~/poky-sumo$ git clone -b sumo https://github.com/meta-qt5/meta-qt5
~/poky-sumo$ git clone -b sumo git://git.yoctoproject.org/meta-security
~/poky-sumo$ git clone -b sumo git://git.yoctoproject.org/meta-raspberrypi
~/poky-sumo$ git clone -b sumo 
```
- Creamos un repositorio para almacenar y compilar la imagen
```
~$ mkdir ~/rpi
~$ cd ~/rpi
```
Y ejecutamos una clonacion para descargar los metas ya preestablecidos para raspberrypi3.
```
~/rpi$ git clone -b sumo git://github.com/jumpnow/meta-rpi
```
E inicializamos el script **oe-init-build-env** para inicializar los directorios de compilación.
```
~/rpi$ cd ~
~$ source poky-sumo/oe-init-build-env ~/rpi/build
```

