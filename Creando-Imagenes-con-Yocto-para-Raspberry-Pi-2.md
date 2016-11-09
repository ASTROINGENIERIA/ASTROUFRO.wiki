# Contexto de Instalación
* Ubuntu 16.04 LTS
* Paquetes necesarios: git, texinfo, gawk, chrpath 
* Se necesitan 50 Gbytes de disco disponibles

# Procedimiento
## 1. Creación de Directorios
Todos el procedimiento se realizará en el subdirectorio `~/software/yocto`
* En `~/software/yocto` se crea un subdirectorio `builds` en donde se guardarán las diferentes imágenes generadas. En el caso de la imagen para el Raspberry Pi 2, crearemos dentro de `imagenes` el subdirectorio `srd` para la imagen correspondiente a una tarjeta sd: `$ mkdir -p ~/software/yocto/builds/sdr`
* Finalmente creamos el subdirectorio en donde se guardarán todos los paquetes bajados desde Internet, necesarios  para generar el build:  `$ mkdir ~/software/yocto/downloads`

## 2. Clonando Repositorios
Ahora clonaremos Yocto desde su repositorio Git.
Para mayor información ver en [Yocto Downloads](https://www.yoctoproject.org/downloads)
<pre>
$ cd ~/software/yocto
</pre>
* Primero, bajamos el código base de Yocto:
<pre>
$ git clone -b jethro git://git.yoctoproject.org/poky.git poky-jethro-2.0
</pre>
* Luego, bajamos los **layers** necesarios para crear los componentes asociados a nuestra imagen:
<pre>
$ git clone git://github.com/balister/meta-sdr.git
$ git clone -b jethro git://github.com/openembedded/meta-openembedded.git
</pre>
* Para el  Raspberry Pi 2, se deben incluir además:
<pre>
$ git clone -b jethro http://git.yoctoproject.org/git/meta-raspberrypi
</pre>

## 3. Configuración Inicial
Una vez que se tenga claro cual será el directorio donde se generará el build, se debe setear este directorio 
mediante el script `oe-init-build-env`. El argumento del script es el directorio donde se generará el build:
<pre>
$ source ~/software/yocto/poky-jethro-2.0/oe-init-build-env ~/software/yocto/builds/sdr
</pre>

## 4. Configuración del: conf/local.conf
* Editar <code>conf/local.conf</code> y setear la variable ''MACHINE ?= ...'' con <code>MACHINE = "raspberrypi2"</code>
* Luego,se define el directorio donde se guardaran los paquetes bajados desde internet:
<pre>
DL_DIR = "/home/jon/software/yocto/downloads"
</pre>

* You can get a list of all packages and their versions installed into your final image by adding the line: <code>BUILDHISTORY_COMMIT ?= "0"</code>
** See [http://www.yoctoproject.org/docs/current/ref-manual/ref-manual.html#var-BUILDHISTORY_COMMIT BUILDHISTORY_COMMIT] for more information. (Note that this will slow your build down!)

* If you wish to use a package manager, consider selecting the desired package type via [http://www.yoctoproject.org/docs/current/ref-manual/ref-manual.html#var-PACKAGE_CLASSES PACKAGE_CLASSES].

## 5. Configuración del: conf/bblayers.conf
Next, we need to inform the build system of where it can find recipes. This is done via the ''conf/bblayers.conf'' file.

Edit this file to add the ''meta-openembedded'' and ''meta-sdr'' layers.

Also, add any of the layers you fetched for your specific hardware platform.  For example, for the Raspberry Pi, your BBLAYERS definition would look similar to this:

<pre>
BBLAYERS ?= " \
  /home/jon/software/yocto/poky-jethro-2.0/meta \
  /home/jon/software/yocto/poky-jethro-2.0/meta-yocto \
  /home/jon/software/yocto/poky-jethro-2.0/meta-yocto-bsp \
  /home/jon/software/yocto/meta-openembedded/meta-oe \
  /home/jon/software/yocto/meta-openembedded/meta-filesystems \
  /home/jon/software/yocto/meta-openembedded/meta-networking \
  /home/jon/software/yocto/meta-openembedded/meta-python \
  /home/jon/software/yocto/meta-sdr \
  /home/jon/software/yocto/meta-raspberrypi \
  /home/zeroc/dev/poky/meta-zeroc \
  "
</pre>

## 6. Builds

### core-image-minimal
As indicated by its name, ''core-image-minimal'' image is a minimalistic build that does little more than allow the platform to boot Linux and a barebones rootfs.  This is very useful in ensuring you have the build environment set up correctly, and verifying that the hardware is operating correctly.  See [https://wiki.yoctoproject.org/wiki/Minimal_Image#Introduction this Yocto wiki page] for more information.

Assuming you're still in the <code>builds/sdr</code> directory (from executing <code>oe-init-build-env</code>), invoke bitbake to build this image:

<code>bitbake core-image-minimal</code>

The very first build will take a long time, as all of the required software is being downloaded and built (including toolchains). Successive builds will be much quicker, as only the components affected by changes will be re-built.

## 6. Copiar el Build en la tarjeta SD:
<pre>
$ dd if=tmp/deploy/images/raspberrypi2/core-image-base-raspberrypi2.rpi-sdimg of=/dev/dispositivo_sdd
$ sync # Espera un par de segundo después de completada la tarea
</pre>
Donde **dispositivo_sdd** corresponde al dispositivo de la tarjeta sd, el cual se puede encontrar ejecutando el comando `df -h`:

<pre>
$ df -h
S.ficheros     Tamaño Usados  Disp Uso% Montado en
udev             3,9G      0  3,9G   0% /dev
tmpfs            789M   9,5M  779M   2% /run
/dev/sda2        909G    51G  812G   6% /
tmpfs            3,9G    37M  3,9G   1% /dev/shm
tmpfs            5,0M   4,0K  5,0M   1% /run/lock
tmpfs            3,9G      0  3,9G   0% /sys/fs/cgroup
/dev/sda1        511M   3,6M  508M   1% /boot/efi
cgmfs            100K      0  100K   0% /run/cgmanager/fs
tmpfs            789M    68K  789M   1% /run/user/1000
/dev/mmcblk0p1   7,4G   4,0K  7,4G   1% /media/pgaleas/y2
</pre>

En este caso el dispositivo sería : `/dev/mmcblk0`
No confundir con: `/dev/mmcblk0p1` que corresponde a la partición `p1` del mismo dispositivo.