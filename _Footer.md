ASTROUFRO - Grupo de AstroIngeniería de la Universidad de La Frontera
# Pre requisitos
### Estacion de trabajo: 
 * Ubuntu 14.04 (LTS) x64
 * 90GB espacio libre en disco duro (particion /home)
 * 8GB ram
 * Conexión a internet
 * Se trabajará desde la terminal del sistema operativo
 * Una memoria Micro SD de 8GB o mas con su respectivo adaptador
### Controlador de versiones GIT
 Comprobar su instalación:
 * $git --version

 De lo contrario, ejecutar:
 * $sudo apt-get update
 * $sudo apt-get install git
### Editor de texto NANO
 Comprobar su instalación:
 * $nano --version
 
 De lo contrario, ejecutar:
 * $sudo apt-get install nano
### Packages necesarios 
 * $sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath
# Crear la imagen
### Clonamos el respositorio Poky (rama master):
 * $git clone git://git.yoctoproject.org/poky
### Dentro de Poky, clonamos el respositorio "meta-zeroc" y "meta-raspberripy":
 * $cd poky/
 * $git clone -b rocko git://github.com/zeroc-ice/meta-zeroc.git
 * $git clone git://git.yoctoproject.org/meta-raspberrypi
### Permanecemos en "poky/" y nos dirigimos al directorio "conf" y editamos el archivo "local.conf":
 * $source oe-init-build-env
 * $nano conf/local.conf

 Agregamos lo siguiente:

BB_NUMBER_THREADS ?= "${@oe.utils.cpu_count()}" 

PARALLEL_MAKE ?= "-j ${@oe.utils.cpu_count()}" 

 Con esto, le decimos al compilador que utilice los nucleos disponibles en nuestro ordenador, lo cual aumenta el rendimiento durante el proceso.

 Ahora buscamos el valor "MACHINE ?= raspberrypi", y lo cambiamos a "MACHINE ?= raspberrypi3".

 Guardamos los cambio con "Ctrl+o", damos a "enter" y salimos con "Ctrl+x".
### Ahora editaremos el archivo "bblayers.conf"
 * $nano conf/bblayers.conf
 Visualizamos los siguiente:
BBLAYERS ?= " \
/home/NombreUsuario/poky/meta \
/home/NombreUsuario/poky/meta-yocto \
/home/NombreUsuario/poky/meta-yocto-bsp \
"
 
 Antes del cierre de comillas, agregamos lo siguiente:

/home/NombreUsuario/poky/meta-zeroc \
/home/NombreUsuario/poky/meta-raspberrypi \

 Entonces, nos debería quedar asi:

BBLAYERS ?= " \
/home/NombreUsuario/poky/meta \
/home/NombreUsuario/poky/meta-yocto \
/home/NombreUsuario/poky/meta-yocto-bsp \
/home/NombreUsuario/poky/meta-zeroc \
/home/NombreUsuario/poky/meta-raspberrypi \
"

 Agregamos lo siguiente:

BBLAYERS_NON_REMOVABLE ?= " \
/home/packt/RASPBERRYPI/poky/meta \
/home/packt/RASPBERRYPI/poky/meta-yocto \
"

Luego, deberia verse así:

\# POKY_BBLAYERS_CONF_VERSION is increased each time build/conf/bblayers.conf

\# changes incompatibly
POKY_BBLAYERS_CONF_VERSION = "2"

BBPATH = "${TOPDIR}"
BBFILES ?= ""

BBLAYERS ?= " \
/home/NombreUsuario/poky/meta \
/home/NombreUsuario/poky/meta-yocto \
/home/NombreUsuario/poky/meta-yocto-bsp \
/home/NombreUsuario/poky/meta-zeroc \
/home/NombreUsuario/poky/meta-raspberrypi \
"

BBLAYERS_NON_REMOVABLE ?= " \
/home/NombreUsuario/poky/meta \
/home/NombreUsuario/poky/meta-yocto \
"

Guardamos y cerramos con el mismo procedimiento ejecutado ateriormente.

Ahora, prodecemos a iniciar el compilador BITBAKE
 * $bitbake rpi-basic-image

## Finalmente, pasamos la imagen al Micro SD:
 * $sudo dd if=/tmp/deploy/images/raspberrypi3/rpi-basic-image.rpi-sdimg of=/dev/mmcblk0
