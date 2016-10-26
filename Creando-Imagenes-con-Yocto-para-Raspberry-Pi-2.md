# Contexto de Instalación
* Ubuntu 16.04 LTS
* Paquetes necesarios: git 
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
First, we'll open and edit the <code>conf/local.conf</code> file. Search for ''MACHINE ?= ...'' and change it to one of the following, per your target platform:

* <code>MACHINE = "wandboard"</code>
* <code>MACHINE = "raspberrypi2"</code>

Next, we'll ensure downloads are placed in the directory we created earlier. Find the line containing ''DL_DIR'' and change as needed, using a full path.

<pre>
DL_DIR = "/home/jon/software/yocto/downloads"
</pre>

For Freescale platforms using the <code>meta-fsl-arm</code> layer, you must review the EULA supplied in that layer, and add the following line to the <code>conf/local.conf</code> to accept it. (This will have no effect for other platforms.)

<code>ACCEPT_FSL_EULA = "1"</code>

Review the rest of this file, as the template describes additional options. Also consider using the following parameters, if they are of interest to you:
* [http://www.yoctoproject.org/docs/current/ref-manual/ref-manual.html#speeding-up-the-build Parallel build parameters]
** By default, all cores will be used. This may slow your machine down, so you may wish to limit the build to half of your cores.

* You can get a list of all packages and their versions installed into your final image by adding the line: <code>BUILDHISTORY_COMMIT ?= "0"</code>
** See [http://www.yoctoproject.org/docs/current/ref-manual/ref-manual.html#var-BUILDHISTORY_COMMIT BUILDHISTORY_COMMIT] for more information. (Note that this will slow your build down!)

* If you wish to use a package manager, consider selecting the desired package type via [http://www.yoctoproject.org/docs/current/ref-manual/ref-manual.html#var-PACKAGE_CLASSES PACKAGE_CLASSES].

==== conf/bblayers.conf ====

Next, we need to inform the build system of where it can find recipes. This is done via the ''conf/bblayers.conf'' file.

Edit this file to add the ''meta-openembedded'' and ''meta-sdr'' layers.

Also, add any of the layers you fetched for your specific hardware platform.  For example, for the Wandboard Quad, your BBLAYERS definition would look similar to this:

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
  /home/jon/software/yocto/meta-fsl-arm \
  /home/jon/software/yocto/meta-fsl-arm-extra \
  "
</pre>

= Builds =

== core-image-minimal ==

As indicated by its name, ''core-image-minimal'' image is a minimalistic build that does little more than allow the platform to boot Linux and a barebones rootfs.  This is very useful in ensuring you have the build environment set up correctly, and verifying that the hardware is operating correctly.  See [https://wiki.yoctoproject.org/wiki/Minimal_Image#Introduction this Yocto wiki page] for more information.

Assuming you're still in the <code>builds/sdr</code> directory (from executing <code>oe-init-build-env</code>), invoke bitbake to build this image:

<code>bitbake core-image-minimal</code>

The very first build will take a long time, as all of the required software is being downloaded and built (including toolchains). Successive builds will be much quicker, as only the components affected by changes will be re-built.
