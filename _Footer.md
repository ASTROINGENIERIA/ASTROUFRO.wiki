ASTROUFRO - Grupo de AstroIngeniería de la Universidad de La Frontera

## Crear una distribución linux para Raspberry Pi 3
### Estacion de trabajo: 
 * Ubuntu 14.04 (LTS) x64
 * 90GB espacio libre en disco duro (particion /home)
 * 8GB ram

### Instalar controlador de versiones GIT
 * $sudo apt-get update
 * $sudo apt-get install git

### Instalar packetes requeridos para el correcto funcionamiento

`$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath`

### Instalación de Poky
> Poky es la distribución de referencia del Proyecto Yocto. Contiene algunos de los componentes básicos (llamados sistema de compilación) de OpenEmbedded y un conjunto de metadatos para crear distribuciones integradas para una serie de objetivos. Es independiente de la plataforma y realiza una compilación cruzada utilizando la herramienta BitBake (un programador de tareas), el núcleo integrado y un conjunto predeterminado de metadatos.

`$ cd`
`$ git clone git://git.yoctoproject.org/poky`

### Instalacion metadata Raspberry pi & Zeroc ice
`cd poky`

`$ git clone git://git.yoctoproject.org/meta-raspberrypi`

`$ git clone -b rocko git://git.yoctoproject.org/poky.git`


 Para ver en que maquinas es funcional, se puede utilizar el siguiente comando

`$ ls ls meta-*/conf/machine/*.conf`

Las que nos interesan son las siguientes 

* raspberrypi0.conf 
* raspberrypi0-wifi.conf 
* raspberrypi2.conf 
* raspberrypi3-64.conf 
* raspberrypi3.conf 
* raspberrypi-cm3.conf 
* raspberrypi-cm.conf 
* raspberrypi.conf 


### Iniciar entorno

`source oe-init-build-env`

> Este es un script para la configuración / inicialización del entorno de compilación. No está destinado a ser ejecutado, sino que debe ser de origen. Su trabajo, entre otros, es inicializar un cierto número de variables de entorno y ubicarse en el directorio de compilación especificado en el argumento. 

En la carpeta _conf_ se crearon dos archivos:

* local.conf: contiene parametros para configurar Bitbake.
* bblayers.conf: lista de capas que bitbake implementará.

### Configuración de local.conf & bblayers.conf

**Configuramos primero local.conf**

`~/poky/build$ vim conf/local.conf`

* Escribimos el nombre de la maquina que vamos a usar en este caso _raspberrypi3_

MACHINE ?= "raspberrypi3"

* Para agregar Zeroc ice a la imagen se necesita insertar lo siguiente:

IMAGE_INSTALL_append = " zeroc-ice zeroc-ice-python"

TOOLCHAIN_TARGET_TASK_append = " zeroc-ice-dev zeroc-ice-staticdev"

PREFERRED_VERSION_zeroc-ice = "3.7.1"

**Configuramos bblayers.conf**

`~/poky/build$ vim conf/bblayers.conf`

* Los layers deben verse de la siguiemte forma \
/home/{USER}/poky/meta \ \
/home/{USER}/poky/meta-yocto \ \
/home/{USER}/poky/meta-yocto-bsp \ \
/home/{USER}/poky/meta-raspberrypi \ \
/home/{USER}/poky/meta-zeroc \ 

### Construyendo imagen Poky

Para ver las imagenes que se pueden crear se puede ejecutar los siguientes comandos \
`$ cd` \
`$ cd poky` \
`$ ls meta*/recipes*/images/*.bb`


