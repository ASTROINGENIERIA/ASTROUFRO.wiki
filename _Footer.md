ASTROUFRO - Grupo de AstroIngeniería de la Universidad de La Frontera
# Pre requisitos
### Estacion de trabajo: 
 * Ubuntu 14.04 (LTS) x64
 * 90GB espacio libre en disco duro (particion /home)
 * 8GB ram
 * Se trabajará desde la terminal del sistema operativo
### Controlador de versiones GIT
 Comprobar su instalación:
 * $git --version

 De lo contrario, ejecutar:
 * $sudo apt-get update
 * $sudo apt-get install git
### Editor de texto NANO
 Comprobar su instalación
 * $nano --version
 
 De lo contrario, ejecutar:
 * $sudo apt-get install nano
### Packages necesarios 
 * $sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath
# Crear la imagen
### Clonar respositorio Poky (rama master) 
 * $git clone git://git.yoctoproject.org/poky
### Dirigirse al directorio "conf" y editar el archivo "local.conf"
 * $cd poky/
 * $source oe-init-build-env
 * $nano conf/local.conf

 Agregamos lo siguiente

BB_NUMBER_THREADS ?= "${@oe.utils.cpu_count()}" 

PARALLEL_MAKE ?= "-j ${@oe.utils.cpu_count()}" 

 Con esto, le decimos al compilador que utilice los nucleos disponibles en nuestro ordenador, lo cual aumenta el rendimiento durante el proceso

 Ahora buscamos el valor "MACHINE ?= raspberrypi", y lo cambiamos a "MACHINE ?= raspberrypi3"

 Guardamos los cambio con "Ctrl+o", damos a "enter" y salimos con "Ctrl+x"

 

