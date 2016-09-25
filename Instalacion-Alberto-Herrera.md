# **Instalacion de "ACS for Dummies"**

En el presente documento se describen los pasos necesarios para poder llevar a cabo la instalacion de Alma Common Software (ACS) en un equipo portatil. En una primera instancia se detallaran las caracteristicas del equipo utilizado para la instalacion, y posteriormente se describira el paso a paso de la misma.

## **Caracteristicas del equipo**
 * Procesador: Intel i3 de tercera generacion con dos nucleos y cuatro hilos (2,4 GHz por nucleo).
 * Ram: 4 GB DDR3.
 * Disco Duro: 500 GB normal.
 * Sistema Operativo: CentOS 6.8 con arquitectura de 32 bits (i386) descargable desde > ftp://ftp.inf.utfsm.cl/pub/Linux/CentOS/6.8/isos/i386/CentOS-6.8-i386-LiveCD.iso .

## **Conocimientos previos a la instalacion**
 * **¿Que arquitectura debo elegir?** A la hora de elegir la arquitectura del sistema CentOS a utilizar, es necesario tener en cuenta que si se posee un equipo con un procesador de la familia Intel la arquitectura correspondiente es la `i386` (en referencia a la familia de procesadores Intel x86 en especifico a la version Intel i80386) arquitectura que define el sistema operativo a 32 bits, o bien `x86_64` (en referencia a la familia de procesadores intel compatibles con arquitecturas de 32 bits y 64 bits), .Si se posee un equipo con un procesador de la familia AMD la arquitectura correspondiente es la `x86_64` o en algunas ocaciones denominado `amd64`. Cabe destacar que la mayoria de los sistemas operativos vienen en ambas versiones (Procesadores basados en el intel 80386 y reconocida como i386, y procesadores basados en arquitectura dual x86_64).

 * **¿Que hacer si no se utiliza el usuario root?** En caso de no utilizar el usuario root, es necesario que el usuario que se este utilizando tenga permisos de super usuario, por lo que es necesario modificar el archivo ubicado en `/etc/sudoers` con cualquier editor de texto plano (vim, nano, gedit, etc) y añadir debajo de la definicion del usuario root el usuario en cuestion añadiendo exactamente los mismos atributos que el usuario root posee, con esto, el usuario utilizado en cuestion podra realizar cualquier tarea que necesite de un super usuario (dentro de ellas la instalacion de paquetes, necesaria para el siguiente paso).
 * **¿Como realizar una instalacion limpia?** Antes de realizar el proceso de instalacion, es recomendable realizar una actualizacion al sistema de gestor de paquetes utilizado por CentOS, para esto es necesario seguir la siguiente cadena de comandos en su orden respectivo. `sudo yum clean all` -> `sudo yum update` -> `sudo yum upgrade` -> `reboot` .

 * **¿Que hace el comando source?** Cuando se ejecuta un script o comando dentro de una consola, este crea un sub proceso (proceso hijo) el cual es ejecutado por la shell (proceso padre), si el comando o script ejecutado realiza modificaciones en las variables de entornos del sistema, estos no seran permanentes sino temporales hasta que la ejecucion del comando o script finalice. Para efectos del proceso de compilacion en la instalacion de ACS, se utiliza el comando `source` de Bash, el cual permite dejar de manera permanente los cambios realizados a la hora de ejecutar un comando o script.

## **Instalacion de ACS**
### Instalacion de las dependencias
 * Nombre del paquete: ksh  (`sudo yum install ksh`)
 * Nombre del paquete: blas-devel (`sudo yum install blas-devel`)
 * Nombre del paquete: expat-devel (`sudo yum install expat-devel`)
 * Nombre del paquete: jdk-1.7.0 (Descargado desde http://www.oracle.com/technetwork/es/java/javase/downloads/jdk7-downloads-1880260.html)
 * Nombre del paquete: pip (`sudo yum install python-pip`)
 * Nombre del paquete  ez_setup (`wget https://bootstrap.pypa.io/ez_setup.py -O - | python`)
 * Nombre del paquete: gcc-g++ (`sudo yum install gcc-c++`) 
 * Nombre del paquete: byacc (`sudo yum install byacc `)
 * Nombre del paquete: patch (`sudo yum install patch `)
 * Nombre del paquete: cvs (`sudo yum install cvs `)
 * Nombre del paquete: subversion (`sudo yum install subversion `)
 * Nombre del paquete: openssh (`sudo yum install openssh `)
 * Nombre del paquete: git (`sudo yum install git `)
 * Nombre del paquete: libX11-devel (`sudo yum install libX11-devel `)
 * Nombre del paquete: libncurses-devel (`sudo yum install ncurses-devel `)
 * Nombre del paquete: libgdbm-devel (`sudo yum install gdbm-devel `)
 * Nombre del paquete: libbz2-devel (`sudo yum install bzip2-devel `)
 * Nombre del paquete: zlib-devel  (`sudo yum install zlib-devel `)
 * Nombre del paquete: libsqllite3-devel  (`sudo yum install sqlite-devel `)
 * Nombre del paquete: openssl-devel (`sudo yum install openssl-devel `)
 * Nombre del paquete: libdb4.5-devel  (`sudo yum install db4-devel `)
 * Nombre del paquete: openldap-devel (`sudo yum install openldap-devel `)
 * Nombre del paquete: libfreetype-devel (`sudo yum install libfreetype-devel `)
 * Nombre del paquete: libpng12-devel (`sudo yum install libpng-devel `)
 * Nombre del paquete: libxml2-devel (`sudo yum install libxml2-devel `)
 * Nombre del paquete: libxslt-devel (`sudo yum install libxslt-devel `)
 * Nombre del paquete: python-virtualenv (`sudo yum install python-virtualenv`)
 * Nombre del paquete: gsl-devel (`sudo yum install gsl-devel `)
 * Nombre del paquete: flex (`sudo yum install flex `)
 * Nombre del paquete: xemacs (`sudo yum install epel-release` y luego `sudo yum install xemacs `)
 * Nombre del paquete: doxygen (`sudo yum install doxygen `)
 * Nombre del paquete: autoconf2.1 (`sudo yum install autoconf213 `)
 * Nombre del paquete: bc (Este paquete ya se encuentra instalado)
 * Nombre del paquete: autoconf (Este paquete ya se encuentra instalado)
 * Nombre del paquete: util-linux (Este paquete ya se encuentra instalado)
 * Nombre del paquete: unzip (Este paquete ya se encuentra instalado)
 * Nombre del paquete: time (Este paquete ya se encuentra instalado)
 * Nombre del paquete: gcc (Este paquete ya se encuentra instalado)
 * Nombre del paquete: make (Este paquete ya se encuentra instalado)
 * Nombre del paquete: gcc-fortran (Este paquete ya se encuentra instalado)
 * Nombre del paquete: vim (Este paquete ya se encuentra instalado)
 * Nombre del paquete: libncursesw-devel (Este paquete ya se encuentra instalado)
 * Nombre del paquete: readline (Este paquete ya se encuentra instalado)
 * Nombre del paquete: gdbm (Este paquete ya se encuentra instalado)
 * Nombre del paquete: xemacs-sumo (Este paquete ya se encuentra instalado)
 * Nombre del paquete: sunrpc (Se ha optado por ignorar este paquete)
 * Nombre del paquete: mintty  (Se ha optado por ignorar este paquete)

### Copia del codigo fuente
 Para esta etapa de la instalacion, es necesario importar el codigo fuente desde el repositorio de ALMA mediante el siguiente comando `sudo git clone https://github.com/ACS-Community/ACS`, este proceso puede tomar mucho tiempo dependiendo de la conexion de red (Con una descarga de 2 Mb/s el proceso tarda al rededor de 30 minutos).

### Compilacion del codigo fuente
 1. Es necesario crear el directorio de alma mediante el comando `sudo mkdir /alma/` y cambiar el propietario de esta al usuario que realizara la compilacion mediante el comando `sudo chown -R <user> /alma` en este caso el usuario es alberto por lo que el comando quedaria como `sudo chown -R Alberto /alma`.

 1. Para la correcta compilacion de todos los productos externos de ACS, es necesario tener definida las variables de entorno de manera correcta ya que si alguna de estas esta mal definida o no existe, la instalacion de cualquiera de los modulos es propensa a fallar. Cuando se copia el codigo fuente, viene en el un bash con la definicion de todas las variables de entorno que la compilacion necesita. Para su correcta carga primero nos ubicaremos como usuario root mediante el comando `sudo -s`, y posteriormente cargaremos las variables de entorno a nuestra bash mediante el comando `source /ACS/LGPL/acsBUILD/config/.acs/.bash_profile.acs`, con esto todas las variables de entorno deberian haber sido cargadas en la bash actual. A modo de prueba una vez realizado el comando anterior al ver a donde apunta por ejemplo la variable `ACE_ROOT` mediante el siguiente comando`echo $ACE_ROOT` deberia apuntar a `/alma/ACS-2015.4/TAO/ACE_wrappers/build/linux`. 

 1. Una vez comprobado el correcto funcionamiento de las variables de entorno, es necesario descargar los productos externos utilizados por la compilacion de ACS, mediante el comando `cd ACS/ExtProd/PRODUCTS` y luego  `source ./download-products.sh` .

 1. Una vez descargados los ficheros necesarios para la compilacion de los productos externos que ACS utiliza, es necesario compilarlos mediante comando `cd /ACS/ExtProd/INSTALL` y luego `source ./buildTools` . Cabe destacar que dicho proceso puede tardar varios minutos incluso horas dependiendo del procesador del equipo, ademas que es necesaria la conexion a internet para una correcta compilacion.

 1. Una vez compiladas todos los productos externos de ACS, entonces es necesario como paso previo a la compilacion de ACS definir dos nuevas variables de entorno mediante los comandos `export MAKE_NOSTATIC=yes` y `export MAKE_NOIFR_CHECK=on`

 1. Por ultimo, ya es posible realizar la compilacion de ACS. Si el proceso es ejecutado en un equipo con procesador multinucleo entonces la compilacion se realizara mediante el siguiente comando `cd /ACS` seguido por `MAKE_PARS=" -j nNucleos " make` donde nNucleos es el numero de nucleos que posea el equipo en el que se trabaja. En este caso el equipo posee 2 nucleos por lo que el comando se ejecutario asi `MAKE_PARS=" -j 2 " make` . En caso de que el procesador no sea multinucleo entonces la compilacion se realizara mediante el siguiente comando `cd /ACS` seguido por `make`.

### **Problemas comunes**
 * _**La compilacion de los sub productos de ACS no estan compilando bien y me marcan "FAILED**_ :En algunas ocaciones a pesar de que se cargan las variables con source, los bash que ejecutan la compilacion (buildTAO, buildPyModules, builJacORB, etc) no son capaces de leer estas variables de entorno, incluso cuando es el proceso padre (que ya lee las variables de entorno) quien lo ejecuta. Para verificar que nuestros archivos buildXXXX estan leyendo de manera correcta las variables de entorno, se utilizara el siguiente comando `sudo gedit /ACS/ExtProd/INSTALL`, con esto se abrira una ventana de editor de texto plano de gedit. Posteriormente buscaremos la parte donde dice `os_discovery` y debajo de esta escribiremos lo siguiente `echo  "***************"`, debajo de esto `echo "ESCRIBIENDO EL VALOR DE ALMASW_ROOTDIR -> $ALMASW_ROOTDIR"`, debajo de esto ` echo "ESCRIBIENDO EL VALOR DE ALMASW_ROOTDIR -> $ALMASW_ROOTDIR"` y debajo de esto`echo "ESCRIBIENDO EL VALOR DE ALMASW_RELEASE -> $ALMASW_RELEASE"` . Posterior a esto ejecutamos el bash con el comando `cd /ACS/ExtProd/INSTALL` y posteriormente `sudo ./buildTAO`, esperamos al rededor de 2 minutos y ya podriamos ver el fichero log de este y ver si es que efectivamente nos grabo en el la direccion de las variables de entorno `ALMASW_ROOTDIR` y `ALMASW_RELEASE`, para ver el log es necesario tipiar el siguiente comando `cd /ACS/ExtProd/INSTALL` y luego `sudo gedit buildTAO.log`, esto abrira una editor de texto plano gedit. El log de buildTAO deberia decir casi al comienzo lo siguiente `ESCRIBIENDO EL VALOR DE ALMASW_ROOTDIR -> /alma` seguido de `ESCRIBIENDO EL VALOR DE ALMASW_RELEASE -> ACS-2015.4`. En caso de que no sea asi, quiere decir que sus ficheros bash encargados de la compilacion (los ficheros buildXXXX, donde XXXX son los distintos paquetes TAO, PyModules, Python, JacORB, etc.) no estan viendo las variables de entorno. Si sus variables de entorno, no estan puediendo ser  visualizadas por los bash de compilacion entonces es necesario agregar al comienzo de cada uno de los archivos, y uno por uno, debajo de `#! /bin/bash` el comando que permite visualizar las variables de entorno `source /ACS/LGPL/acsBUILD/config/.acs/.bash_profile.acs`, para agregar esta linea recordar que es necesario utilizar el comando `sudo gedit /ACS/ExtProd/INSTALL/buildXXXX ` donde XXXX es el nombre del paquete TAO, PyModules, Python, etc. hasta completarlos todos. Esto dejara que cada bash por su propia cuenta verifique las variables de entorno y por ende tenga acceso a ella. Como paso adicional mediante el comando `ctrl+f`, tipiar `mkdir` y verificar que en todos estos archivos los mkdir esten siendo ejecutados con el flag `-p`. de manera que todos esten `mkdir -p directorio/creado/en/cuestion` donde directorio/creado/en/cuestion es el directorio que se desee crear dentro del bash. 



### **REFERENCIAS**
 * Instalacion de paquetes rpm en CentOS: http://www.linux-es.org/node/672

 * Configuracion de variables de entorno basicas: http://www.webtutoriales.com/articulos/configurar-variables-de-entorno-en-linux

 * Como fucniona el comando source: http://www.aradaen.com/tips-y-trucos/comando-source-evitando-la-creacion-de-subprocesos-en-bash/

 * Como funciona el comando yum: http://soyadmin.com/2015/04/guia-y-uso-del-comando-yum-en-linux-centos-red-hat-y-fedora/










#***PROBLEMAS***

1- Para poder hacer un usuario superusuario (todos los privilegios) es necesario modificar el archivo /etc/sudoers y agregar el debajo de root el usuario en cuestion con ALL=(ALL)	ALL. {**SOLUCIONADO**}


2-Para poder hacer la compilacion del modulo PyModule fue necesario instalar pip (yum install python-pip) y ademas obtener el easy_setup (wget https://bootstrap.pypa.io/ez_setup.py -O - | python) {**SOLUCIONADO**}

3-Para poder hacer la compilacion del modulo Python fue necesario modificar el bash de compilacion buildPython que tenia un error al momento de asignar la variable de entorno PYTHON_ROOT (Queda pendiente el ver si modificar en el bash encargado de definir las variables de entornos, afecta en algo para el posterior funcionamiento de ACS, a modo de ejemplo en el equipo la ruta de python no se encuentra dentro de la carpeta /alma como lo propone el bash de variables de entorno si no mas bien se encuentra dentro de /usr/python) por lo que se seteo manualmente (cp /ACS/ExtProd/PRODUCTS/compileall.py "/usr/lib/python$PYTHONVER/") la copia de una libreria que anteriormente estaba de manera dinamica. Lamentablemente por alguna razon el bash de ACS no setea correctamente la variable de entorno de PYTHON_ROOT. {**SOLUCIONADO**}

4-El bash de variables de entorno de ACS esta seteando de manera erronea las direcciones a las que estas apuntan. {**SOLUCIONADO**}

5-Como conclusion general, por alguna razon al momento de seleccionar como fuente de definicion de variables de entorno la bash de ACS no apunta las variables o no las registra como deberia ser. Cuando se realiza el source desde una consola se pueden comprobar sus valores mediante un echo $nombre_variable pero revisando los bash que realizan las compilaciones he podido notar que estos no reciben estos punteros, a modo de ejemplo en el buildTAO, de tantas que se ocupan hay 3 en particular con las que saque esta conclusion ACE_ROOT_DIR la cual apunta a nulo ACE_ROOT la cual tambien apunta a nulo y que se define a partir de la anterior en el archivo bashrc de ACS. {**SOLUCIONADO**}

6. Como solucion (Hasta el momento) al problema de la definicion de variables de entorno que vienen en el archivo de ACS, se modifico directamente cada uno de los bash buildXXXX (donde XXXX es el paquete respectivo por ejemeplo TAO, PyModules, Python, etc) agregandoles la sentencia que les define las variables de entorno para ese ambiente (bash en ejecucion) de esta manera las variables al menos durante la compilacion estan definidas, lamentablemente una vez finalizado el bash estas variables se vuelven a borrar (¿Por que? ni idea). Esto soluciona por ahora la compilacion. {**SOLUCIONADO**}

7. A la hora de realizar la compilacion de ACS, no se encuentra el package de java `alma.ACSErr.ErrorTrace`
