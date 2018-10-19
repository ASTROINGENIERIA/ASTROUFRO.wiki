ASTROUFRO - Grupo de AstroIngeniería de la Universidad de La Frontera

## Crear una distribución linux para Raspberry Pi 3
### Estacion de trabajo: 
 * Ubuntu 14.04 (LTS) x64
 * 90GB espacio libre en disco duro (particion /home)
 * 8GB ram
 * Conexión a internet
### Editor de textos NANO
 Verificar si esta instalado:

`$nano --version` 
 
 De lo contrario, ejecutar:

`$sudo apt-get install nano`

### Instalar controlador de versiones GIT:
`$sudo apt-get update`

`$sudo apt-get install git`

### Instalar packetes requeridos para el correcto funcionamiento

`$sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath`

### Instalación de Poky
> Poky es la distribución de referencia del Proyecto Yocto. Contiene algunos de los componentes básicos (llamados sistema de compilación) de OpenEmbedded y un conjunto de metadatos para crear distribuciones integradas para una serie de objetivos. Es independiente de la plataforma y realiza una compilación cruzada utilizando la herramienta BitBake (un programador de tareas), el núcleo integrado y un conjunto predeterminado de metadatos.

`$git clone git://git.yoctoproject.org/poky`

### Instalacion metadata Raspberry pi & Zeroc ice
`$cd poky`

`$git clone git://git.yoctoproject.org/meta-raspberrypi`

`$git clone -b rocko git://git.yoctoproject.org/poky.git`


 Para ver en que maquinas es funcional, se puede utilizar el siguiente comando

`$ls meta-*/conf/machine/*.conf`

Las que nos interesan son las siguientes 

* raspberrypi0.conf \
* raspberrypi0-wifi.conf \
* raspberrypi2.conf \
* raspberrypi3-64.conf \
* raspberrypi3.conf \
* raspberrypi-cm3.conf \
* raspberrypi-cm.conf \
* raspberrypi.conf 


### Iniciar entorno

`$source oe-init-build-env`

> Este es un script para la configuración / inicialización del entorno de compilación. No está destinado a ser ejecutado, sino que debe ser de origen. Su trabajo, entre otros, es inicializar un cierto número de variables de entorno y ubicarse en el directorio de compilación especificado en el argumento. 

En la carpeta _conf_ se crearon dos archivos:
* local.conf: contiene parametros para configurar Bitbake.

* bblayers.conf: lista de capas que bitbake implementará.

 




