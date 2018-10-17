# Integrantes
* Eduardo Queupumil
* Sebastian Diez
# Imagen Yocto para el Raspberry Pi
Se realizo la instalación de un sistema básico para una raspberrypi3 con la rama de poky-sumo(ultima versión disponible) a través del sistema operativo Debían.

## Requerimientos de la maquina host
- Debian 9.0 Stretch.
- Equipo que soporte en.US-UTF8.
- Paquetes necesarios: git 1.7.8(mínimo), gawk, tar1.24 ,python 2.7.3(mínimo, pero no 3.x por que no es soportado), sudo.
- 50 Gb de espacio disponible en el disco.  

## Procedimiento

### Creación de Directorios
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

### Customizamos los ficheros de configuracion
Copiamos desde meta-rpi/conf a build/conf
```
~$ cd rpi
~/rpi$ cp meta-rpi/conf/local.conf.sample build/conf/local.conf
~/rpi$ cp meta-rpi/conf/bblayers.conf.sample build/conf/bblayers.conf
```
- Editamos los ficheros de configuracion
**BBlayers.conf**
Añadimos los metas correspondientes a los archivos de configuración, bibliotecas de python, perl, conexión de red, entre otros mas.
```
# POKY_BBLAYERS_CONF_VERSION is increased each time build/conf/bblayers.conf
# changes incompatibly
POKY_BBLAYERS_CONF_VERSION = "2"

BBPATH = "${TOPDIR}"
BBFILES ?= ""

BBLAYERS ?= " \
    ${HOME}/poky-sumo/meta \
    ${HOME}/poky-sumo/meta-poky \
    ${HOME}/poky-sumo/meta-openembedded/meta-oe \
    ${HOME}/poky-sumo/meta-openembedded/meta-multimedia \
    ${HOME}/poky-sumo/meta-openembedded/meta-networking \
    ${HOME}/poky-sumo/meta-openembedded/meta-perl \
    ${HOME}/poky-sumo/meta-openembedded/meta-python \
    ${HOME}/poky-sumo/meta-qt5 \
    ${HOME}/poky-sumo/meta-raspberrypi \
    ${HOME}/poky-sumo/meta-security \
    ${HOME}/rpi/meta-rpi \
    ${HOME}/meta-yocto/meta-zeroc-rocko \
"
```
**local.conf**
En la opción del tipo de sistema embebido que ocuparemos, seleccionamos raspberrypi3
```
# Choose the board you are building for
#MACHINE="raspberrypi"
#MACHINE="raspberrypi0"
#MACHINE="raspberrypi0-wifi"
#MACHINE="raspberrypi2"
MACHINE = "raspberrypi3"
#MACHINE="raspberrypi-cm"
#MACHINE="raspberrypi-cm3"
```
Añadimos al final del fichero, los layers de zeroc-ice. 
```
IMAGE_INSTALL_append = " zeroc-ice zeroc-ice-python"
Preferred_Version_zeroc-ice="3.7.1"
```
NO modificaremos las configuracion TMPDIR, DL_DIR, SSTATE_DIR y los dejaremos con las propiedades por  DEFAULT.

Lo que si podemos modificar es 
```
INHERIT += "extrausers"
EXTRA_USERS_PARAMS = "usermod -P jumpnowtek root; "
```
donde creamos un usuario preferente, "root" con la contraseña "jumpowtek".
podemos comentar estas dos lineas y escribir **EXTRA_IMAGE_FEATURES = "debug-tweaks"** para dejar a los usuarios sin contraseñas, quedando de la siguiente forma:
```
EXTRA_IMAGE_FEATURES = "debug-tweaks"
#INHERIT += "extrausers"
#EXTRA_USERS_PARAMS = "usermod -P jumpnowtek root; "
```

### Ejecución de la compilación
Desde el directorio home ejecutamos el comando
```
~$ source poky-sumo/oe-init-build-env ~/rpi/build
```
el cual nos desplegara el siguiente menu de opciones:
```
### Shell environment set up for builds. ###

You can now run 'bitbake '

Common targets are:
    core-image-minimal
    core-image-sato
    meta-toolchain
    meta-toolchain-sdk
    adt-installer
    meta-ide-support

You can also run generated qemu images with a command like 'runqemu qemux86'
~/rpi/build$
```
En el cual podremos seleccionar el tipo de imagen que queremos compilar, nosotros compilaremos con comando distinto a todos los indicados en `Common Targets are:`, ejecutaremos:
```
~/rpi/build$ bitbake console-image
```
El cual es una imagen sin ambiente de escritorio, pero mas completa a la `core-image-minimal`.

-Se en el caso de que sucedan errores al momento de compilar la imagen, tanto por errores de bibliotecas o descargs fallidas, ejecutamos los comandos:
```
~/rpi/build$ bitbake -c cleansstate zip
~/rpi/build$ bitbake zip
```
y repetimos la compilacion de la imagen:
```
~/rpi/build$ bitbake console-image
```
