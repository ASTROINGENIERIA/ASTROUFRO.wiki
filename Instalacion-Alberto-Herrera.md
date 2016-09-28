# **Instalacion de "ACS for Dummies"**

En el presente documento se describen los pasos necesarios para poder llevar a cabo la instalacion de Alma Common Software (ACS) en un equipo portatil. En una primera instancia se detallaran las caracteristicas del equipo utilizado para la instalacion, y posteriormente se describira el paso a paso de la misma.

## **CARACTERISTICAS DEL EQUIPO**
 * Procesador: Intel i3 de tercera generacion con dos nucleos y cuatro hilos (2,4 GHz por nucleo).
 * Ram: 4 GB DDR3.
 * Disco Duro: 500 GB normal.
 * Sistema Operativo: CentOS 6.8 con arquitectura de 32 bits (i386) descargable desde > ftp://ftp.inf.utfsm.cl/pub/Linux/CentOS/6.8/isos/i386/CentOS-6.8-i386-LiveCD.iso .

## **CONOCIMIENTOS PREVIOS A LA INSTALACION**
 * **¿Que arquitectura debo elegir?** A la hora de elegir la arquitectura del sistema CentOS a utilizar, es necesario tener en cuenta que si se posee un equipo con un procesador de la familia Intel la arquitectura correspondiente es la `i386` (en referencia a la familia de procesadores Intel x86 en especifico a la version Intel i80386) arquitectura que define el sistema operativo a 32 bits, o bien `x86_64` (en referencia a la familia de procesadores intel compatibles con arquitecturas de 32 bits y 64 bits), .Si se posee un equipo con un procesador de la familia AMD la arquitectura correspondiente es la `x86_64` o en algunas ocaciones denominado `amd64`. Cabe destacar que la mayoria de los sistemas operativos vienen en ambas versiones (Procesadores basados en el intel 80386 y reconocida como i386, y procesadores basados en arquitectura dual x86_64).

 * **¿Que hacer si no se utiliza el usuario root?** En caso de no utilizar el usuario root, es necesario que el usuario que se este utilizando tenga permisos de super usuario, por lo que es necesario modificar el archivo ubicado en `/etc/sudoers` con cualquier editor de texto plano (vim, nano, gedit, etc) y añadir debajo de la definicion del usuario root el usuario en cuestion añadiendo exactamente los mismos atributos que el usuario root posee, con esto, el usuario utilizado en cuestion podra realizar cualquier tarea que necesite de un super usuario (dentro de ellas la instalacion de paquetes, necesaria para el siguiente paso).
 * **¿Como realizar una instalacion limpia?** Antes de realizar el proceso de instalacion, es recomendable realizar una actualizacion al sistema de gestor de paquetes utilizado por CentOS, para esto es necesario seguir la siguiente cadena de comandos en su orden respectivo. `sudo yum clean all` -> `sudo yum update` -> `sudo yum upgrade` -> `reboot` .

 * **¿Que hace el comando source?** Cuando se ejecuta un script o comando dentro de una consola, este crea un sub proceso (proceso hijo) el cual es ejecutado por la shell (proceso padre), si el comando o script ejecutado realiza modificaciones en las variables de entornos del sistema, estos no seran permanentes sino temporales hasta que la ejecucion del comando o script finalice. Para efectos del proceso de compilacion en la instalacion de ACS, se utiliza el comando `source` de Bash, el cual permite dejar de manera permanente los cambios realizados a la hora de ejecutar un comando o script.

## **INSTALACION DE ACS**
### Instalacion de las dependencias
Para la instalacion de los siguientes paquetes utilizaremos es necesario tipiar el siguiente comando `sudo su -` para posicionarnos como usuario root, A continuacion se detallan las dependencias descargadas, para la instalacion de estas dirijase directamente al final de estas seccion:
 
 * Nombre del paquete: epel-release (`sudo yum install epel-release`)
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
 * Nombre del paquete: libfreetype-devel (`sudo yum install freetype-devel `)
 * Nombre del paquete: libpng12-devel (`sudo yum install libpng-devel `)
 * Nombre del paquete: libxml2-devel (`sudo yum install libxml2-devel `)
 * Nombre del paquete: libxslt-devel (`sudo yum install libxslt-devel `)
 * Nombre del paquete: python-virtualenv (`sudo yum install python-virtualenv`)
 * Nombre del paquete: gsl-devel (`sudo yum install gsl-devel `)
 * Nombre del paquete: flex (`sudo yum install flex `)
 * Nombre del paquete: xemacs (`sudo yum install xemacs `)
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

 * Instalacion(Recuerde haber ejecutado el comando `sudo su -`): 
  * `cd /; yum clean all; yum update -y; yum upgrade -y; yum install -y ksh blas-devel expat-devel gcc-c++ byacc patch cvs subversion openssh git libX11-devel ncurses-devel gdbm-devel bzip2-devel zlib-devel sqlite-devel openssl-devel db4-devel openldap-devel freetype-devel libpng-devel libxml2-devel libxslt-devel gsl-devel flex epel-release doxygen autoconf213; yum list -y;  yum install -y xemacs python-pip python-virtualenv; yum list -y; wget https://bootstrap.pypa.io/ez_setup.py -O - | python; git clone https://bitbucket.org/AlbertoHP/jdk; rpm -ivh /jdk/jdk-7u79-linux-i586.rpm; rm -rf /jdk; pip install Pygments==2.0.2 Sphinx==1.3.1 alabaster==0.7.3 argparse==1.3.0 astroid==1.3.6 coverage==3.7.1 distribute==0.7.3 docutils==0.12 ipython==1.2.1 linecache2==1.0.0 logilab-common==0.63.2 mock==1.0.1 nose==1.3.6 numpy==1.9.2 pylint==1.4.3 pythoscope==0.4.3 pytz==2015.2 six==1.9.0 snakefood==1.4 snowballstemmer==1.2.0 sphinx-rtd-theme==0.1.7 traceback2==1.4.0 unittest2==1.0.1 Babel==1.3 Jinja2==2.7.3 MarkupSafe==0.23; git clone https://bitbucket.org/AlbertoHP/acs; unzip /acs/ACS-master.zip; cp -rf /ACS-master/ /ACS; rm -rf /ACS-master; rm -rf /acs; mkdir /alma; source /ACS/LGPL/acsBUILD/config/.acs/.bash_profile.acs; git clone https://bitbucket.org/AlbertoHP/acs_extprod; rm -rf /ACS/ExtProd/PRODUCTS/; cp -rf /acs_extprod/ /ACS/ExtProd/PRODUCTS/; rm -rf /acs_extprod/; cd /ACS/ExtProd/INSTALL/; source ./buildTools`

### Copia del codigo fuente
 Para esta etapa de la instalacion, es necesario importar el codigo fuente desde el repositorio de ALMA mediante el siguiente comando `cd /` y posteriormente `sudo git clone https://github.com/ACS-Community/ACS`, este proceso puede tomar mucho tiempo dependiendo de la conexion de red (Con una descarga de 2 Mb/s el proceso tarda al rededor de 30 minutos).

### Compilacion del codigo fuente
 1. Es necesario crear el directorio de alma mediante el comando `sudo mkdir /alma/` y cambiar el propietario de esta al usuario que realizara la compilacion mediante el comando `sudo chown -R <user> /alma` en este caso el usuario es alberto por lo que el comando quedaria como `sudo chown -R Alberto /alma`.

 1. Para la correcta compilacion de todos los productos externos de ACS, es necesario tener definida las variables de entorno de manera correcta ya que si alguna de estas esta mal definida o no existe, la instalacion de cualquiera de los modulos es propensa a fallar. Cuando se copia el codigo fuente, viene en el un bash con la definicion de todas las variables de entorno que la compilacion necesita. Para su correcta carga primero nos ubicaremos como usuario root mediante el comando `sudo -s`, y posteriormente cargaremos las variables de entorno a nuestra bash mediante el comando `source /ACS/LGPL/acsBUILD/config/.acs/.bash_profile.acs`, con esto todas las variables de entorno deberian haber sido cargadas en la bash actual. A modo de prueba una vez realizado el comando anterior al ver a donde apunta por ejemplo la variable `ACE_ROOT` mediante el siguiente comando`echo $ACE_ROOT` deberia apuntar a `/alma/ACS-2015.4/TAO/ACE_wrappers/build/linux`. 

 1. Una vez comprobado el correcto funcionamiento de las variables de entorno, es necesario descargar los productos externos utilizados por la compilacion de ACS, mediante el comando `cd ACS/ExtProd/PRODUCTS` y luego  `source ./download-products.sh` .

 1. Una vez descargados los ficheros necesarios para la compilacion de los productos externos que ACS utiliza, es necesario compilarlos mediante comando `cd /ACS/ExtProd/INSTALL` y luego `source ./buildTools` . Cabe destacar que dicho proceso puede tardar varios minutos incluso horas dependiendo del procesador del equipo, ademas que es necesaria la conexion a internet para una correcta compilacion.

 1. (**ESTE PASO NO ESTA PROBADO OFICIALMENTE, OMITIR HASTA COMPROBARLO**) A veces, la compilacion del modulo buildPyModules a pesar de que aparece como compilada (OK) esta en realidad no lo esta, debido a que no es capaz de obtener librerias tales como pytz, six, numpy, etc. Para asegurarnos de que el Python con el que trabajara ACS tiene las librerias necesarias tipiaremos el siguiente comando `sudo -s` seguido de `rm -rf /alma/ACS-2015.4/Python/include/python2.6; rm -rf /alma/ACS-2015.4/Python/bin/python2.6; rm -rf /alma/ACS-2015.4/Python/lib/python2.6; cp -rf /usr/bin/python2.6 /alma/ACS-2015.4/Python/bin/; cp -rf /usr/include/python2.6 /alma/ACS-2015.4/Python/include/; cp -rf /usr/lib/python2.6 /alma/ACS-2015.4/Python/lib/`, con esto copiaremos manualmente todas las librerias de Python del sistema CentOS al Python utilizado por ACS. Posteriormente procederemos a compilar nuevamente el modulo buildPyModules mediante el siguiente comando `sudo -s` y luego `source /ACS/LGPL/acsBUILD/config/.acs/.bash_profile.acs; cd /ACS/ExtProd/INSTALL/; source ./buildPyModules`

 1. Una vez compiladas todos los productos externos de ACS, entonces es necesario como paso previo a la compilacion de ACS definir dos nuevas variables de entorno mediante los comandos `export MAKE_NOSTATIC=yes` y `export MAKE_NOIFR_CHECK=on`

 1. Por ultimo, ya es posible realizar la compilacion de ACS. Si el proceso es ejecutado en un equipo con procesador multinucleo entonces la compilacion se realizara mediante el siguiente comando `cd /ACS` seguido por `MAKE_PARS=" -j nNucleos " make` donde nNucleos es el numero de nucleos que posea el equipo en el que se trabaja. En este caso el equipo posee 2 nucleos por lo que el comando se ejecutario asi `MAKE_PARS=" -j 2 " make` . En caso de que el procesador no sea multinucleo entonces la compilacion se realizara mediante el siguiente comando `cd /ACS` seguido por `make`.















## **PROBLEMAS COMUNES**
 * _**La compilacion de los sub productos de ACS no estan compilando bien y me marcan "FAILED**_ :En algunas ocaciones a pesar de que se cargan las variables con source, los bash que ejecutan la compilacion (buildTAO, buildPyModules, builJacORB, etc) no son capaces de leer estas variables de entorno, incluso cuando es el proceso padre (que ya lee las variables de entorno) quien lo ejecuta. Para verificar que nuestros archivos buildXXXX estan leyendo de manera correcta las variables de entorno, se utilizara el siguiente comando `sudo gedit /ACS/ExtProd/INSTALL`, con esto se abrira una ventana de editor de texto plano de gedit. Posteriormente buscaremos la parte donde dice `os_discovery` y debajo de esta escribiremos lo siguiente `echo  "***************"`, debajo de esto `echo "ESCRIBIENDO EL VALOR DE ALMASW_ROOTDIR -> $ALMASW_ROOTDIR"`, debajo de esto ` echo "ESCRIBIENDO EL VALOR DE ALMASW_ROOTDIR -> $ALMASW_ROOTDIR"` y debajo de esto`echo "ESCRIBIENDO EL VALOR DE ALMASW_RELEASE -> $ALMASW_RELEASE"` . Posterior a esto ejecutamos el bash con el comando `cd /ACS/ExtProd/INSTALL` y posteriormente `sudo ./buildTAO`, esperamos al rededor de 2 minutos y ya podriamos ver el fichero log de este y ver si es que efectivamente nos grabo en el la direccion de las variables de entorno `ALMASW_ROOTDIR` y `ALMASW_RELEASE`, para ver el log es necesario tipiar el siguiente comando `cd /ACS/ExtProd/INSTALL` y luego `sudo gedit buildTAO.log`, esto abrira una editor de texto plano gedit. El log de buildTAO deberia decir casi al comienzo lo siguiente `ESCRIBIENDO EL VALOR DE ALMASW_ROOTDIR -> /alma` seguido de `ESCRIBIENDO EL VALOR DE ALMASW_RELEASE -> ACS-2015.4`. En caso de que no sea asi, quiere decir que sus ficheros bash encargados de la compilacion (los ficheros buildXXXX, donde XXXX son los distintos paquetes TAO, PyModules, Python, JacORB, etc.) no estan viendo las variables de entorno. Si sus variables de entorno, no estan puediendo ser  visualizadas por los bash de compilacion entonces es necesario agregar al comienzo de cada uno de los archivos, y uno por uno, debajo de `#! /bin/bash` el comando que permite visualizar las variables de entorno `source /ACS/LGPL/acsBUILD/config/.acs/.bash_profile.acs`, para agregar esta linea recordar que es necesario utilizar el comando `sudo gedit /ACS/ExtProd/INSTALL/buildXXXX ` donde XXXX es el nombre del paquete TAO, PyModules, Python, etc. hasta completarlos todos. Esto dejara que cada bash por su propia cuenta verifique las variables de entorno y por ende tenga acceso a ella. Como paso adicional mediante el comando `ctrl+f`, tipiar `mkdir` y verificar que en todos estos archivos los mkdir esten siendo ejecutados con el flag `-p`. de manera que todos esten `mkdir -p directorio/creado/en/cuestion` donde directorio/creado/en/cuestion es el directorio que se desee crear dentro del bash. 



## **REFERENCIAS**
 * Instalacion de paquetes rpm en CentOS: http://www.linux-es.org/node/672

 * Configuracion de variables de entorno basicas: http://www.webtutoriales.com/articulos/configurar-variables-de-entorno-en-linux

 * Como fucniona el comando source: http://www.aradaen.com/tips-y-trucos/comando-source-evitando-la-creacion-de-subprocesos-en-bash/

 * Como funciona el comando yum: http://www.linuxcommand.org/man_pages/yum8.html

 * Como utilizar git: http://rogerdudler.github.io/git-guide/index.es.html










#***PROBLEMAS***

 * A la hora de realizar la compilacion de ACS, no se encuentra el package de java `alma.ACSErr.ErrorTrace`


 * buildOpenSpliceDDS -> OpenSpliceDDSV5.3-x86.linux2.6-gcc412-gnuc25-HDE.tar.gz (FALTA ESTE ARCHIVO)

 * buildAnt -> error de Java en testURLKeystoreHTTP (Unico error de 1666 test realizados, compilacion exitosa pero los test no)
Error	jarsigner returned: 1

/alma/ACS-2015.4/apache-ant-1.9.3/src/etc/testcases/taskdefs/signjar.xml:97: jarsigner returned: 1
at org.apache.tools.ant.taskdefs.ExecTask.runExecute(ExecTask.java:643)
at org.apache.tools.ant.taskdefs.ExecTask.runExec(ExecTask.java:669)
at org.apache.tools.ant.taskdefs.ExecTask.execute(ExecTask.java:495)
at org.apache.tools.ant.taskdefs.SignJar.signOneJar(SignJar.java:488)
at org.apache.tools.ant.taskdefs.SignJar.execute(SignJar.java:403)
at org.apache.tools.ant.UnknownElement.execute(UnknownElement.java:292)
at sun.reflect.GeneratedMethodAccessor4.invoke(Unknown Source)
at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
at java.lang.reflect.Method.invoke(Method.java:606)
at org.apache.tools.ant.dispatch.DispatchUtils.execute(DispatchUtils.java:106)
at org.apache.tools.ant.Task.perform(Task.java:348)
at org.apache.tools.ant.Target.execute(Target.java:435)
at org.apache.tools.ant.Target.performTasks(Target.java:456)
at org.apache.tools.ant.Project.executeSortedTargets(Project.java:1393)
at org.apache.tools.ant.Project.executeTarget(Project.java:1364)
at org.apache.tools.ant.BuildFileTest.executeTarget(BuildFileTest.java:324)
at org.apache.tools.ant.taskdefs.SignJarTest.testURLKeystoreHTTP(SignJarTest.java:97)
at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
at java.lang.reflect.Method.invoke(Method.java:606)
at junit.framework.TestCase.runTest(TestCase.java:176)
at junit.framework.TestCase.runBare(TestCase.java:141)
at junit.framework.TestResult$1.protect(TestResult.java:122)
at junit.framework.TestResult.runProtected(TestResult.java:142)
at junit.framework.TestResult.run(TestResult.java:125)
at junit.framework.TestCase.run(TestCase.java:129)
at junit.framework.TestSuite.runTest(TestSuite.java:255)
at junit.framework.TestSuite.run(TestSuite.java:250)
at org.apache.tools.ant.taskdefs.optional.junit.JUnitTestRunner.run(JUnitTestRunner.java:532)
at org.apache.tools.ant.taskdefs.optional.junit.JUnitTestRunner.launch(JUnitTestRunner.java:1165)
at org.apache.tools.ant.taskdefs.optional.junit.JUnitTestRunner.main(JUnitTestRunner.java:988)


 * buildPyModules -> No puede importar el modulo pytz pero este si esta instalado en el sistema ?? ¿¿.
			SOLUCION: `sudo pip install Pygments==2.0.2 Sphinx==1.3.1 alabaster==0.7.3 argparse==1.3.0 astroid==1.3.6 coverage==3.7.1 distribute==0.7.3 docutils==0.12 ipython==1.2.1 linecache2==1.0.0 logilab-common==0.63.2 mock==1.0.1 nose==1.3.6 numpy==1.9.2 pylint==1.4.3 pythoscope==0.4.3 pytz==2015.2 six==1.9.0 snakefood==1.4 snowballstemmer==1.2.0 sphinx-rtd-theme==0.1.7 traceback2==1.4.0 unittest2==1.0.1 Babel==1.3 Jinja2==2.7.3 MarkupSafe==0.23`

Despues es necesario tipiar los siguientes comandos `sudo -s; rm -rf /alma/ACS-2015.4/Python/include/python2.6; rm -rf /alma/ACS-2015.4/Python/bin/python2.6; rm -rf /alma/ACS-2015.4/Python/lib/python2.6; cp -rf /usr/bin/python2.6 /alma/ACS-2015.4/Python/bin/; cp -rf /usr/include/python2.6 /alma/ACS-2015.4/Python/include/; cp -rf /usr/lib/python2.6 /alma/ACS-2015.4/Python/lib/`

############ Estos paquetes no se instalan al hacer el make: 
############LGPL/Tools/extpy SRC
############LGPL/Tools/extidl WS
############LGPL/CommonSoftware/xmlpybind SRC
############LGPL/CommonSoftware/acserridl WS
############LGPL/CommonSoftware/acsidlcommon WS
############LGPL/CommonSoftware/acsutil WS
############GPL/CommonSoftware/acsstartup SRC
############LGPL/CommonSoftware/loggingidl WS
############LGPL/CommonSoftware/logging WS
############LGPL/CommonSoftware/acserr WS
############LGPL/CommonSoftware/acserrTypes WS
############LGPL/CommonSoftware/acsQoS WS
############LGPL/CommonSoftware/acsthread WS
############LGPL/CommonSoftware/acscomponentidl WS
############LGPL/CommonSoftware/cdbidl WS
############LGPL/CommonSoftware/maciidl WS
############LGPL/CommonSoftware/baciidl WS
############LGPL/CommonSoftware/acsncidl WS
############LGPL/CommonSoftware/acsjlog SRC
############LGPL/CommonSoftware/repeatGuard WS
############LGPL/CommonSoftware/loggingtsTypes WS
############LGPL/CommonSoftware/jacsutil2 SRC
############ LGPL/CommonSoftware/cdb WS
############ LGPL/CommonSoftware/cdbChecker SRC
############ LGPL/CommonSoftware/codegen SRC
############ LGPL/CommonSoftware/cdb_rdb SRC
############ LGPL/CommonSoftware/acsalarmidl WS
############ LGPL/CommonSoftware/acsalarm SRC
############ LGPL/CommonSoftware/acsContainerServices WS
############ LGPL/CommonSoftware/acscomponent WS
############ LGPL/CommonSoftware/recovery WS
############ LGPL/CommonSoftware/basenc WS
############ LGPL/CommonSoftware/archiveevents WS
############ LGPL/CommonSoftware/parameter SRC
############ LGPL/CommonSoftware/baci WS
############ LGPL/CommonSoftware/enumprop WS
############ LGPL/CommonSoftware/acscallbacks SRC
############ LGPL/CommonSoftware/acsdaemonidl WS
############ LGPL/CommonSoftware/jacsalarm SRC
############ LGPL/CommonSoftware/jmanager SRC
############ LGPL/CommonSoftware/maci WS
############ LGPL/CommonSoftware/task SRC
############ LGPL/CommonSoftware/acstime WS
############ LGPL/CommonSoftware/acsnc WS
############ LGPL/CommonSoftware/acsncdds SRC
############ LGPL/CommonSoftware/acsdaemon WS
############ LGPL/CommonSoftware/acslog WS
############ LGPL/CommonSoftware/acstestcompcpp SRC
############ LGPL/CommonSoftware/acsexmpl WS
############ LGPL/CommonSoftware/jlogEngine SRC
############ LGPL/CommonSoftware/acspycommon SRC
############ LGPL/CommonSoftware/acsalarmpy SRC
############ LGPL/CommonSoftware/acspy SRC
############ LGPL/CommonSoftware/define WS
############ LGPL/CommonSoftware/acstestentities SRC
############ LGPL/CommonSoftware/jcont SRC
############ LGPL/CommonSoftware/jcontnc SRC
############ LGPL/CommonSoftware/nsStatisticsService SRC
############ LGPL/CommonSoftware/jcontexmpl SRC
############ LGPL/CommonSoftware/jbaci SRC
############ LGPL/CommonSoftware/monitoring MAIN
############ LGPL/CommonSoftware/acssamp WS
############ LGPL/CommonSoftware/mastercomp SRC
############ LGPL/CommonSoftware/acscommandcenter SRC
############ LGPL/CommonSoftware/acssim SRC
############ LGPL/CommonSoftware/bulkDataNT SRC
############ LGPL/CommonSoftware/bulkData SRC
############ LGPL/CommonSoftware/containerTests MAIN
############ LGPL/CommonSoftware/acscourse WS
############ Benchmark/util SRC

 * buildTAO -> Compilacion exitosa, pero dentro del registro se encontro que falta el siguiente archivo DLSYM_VX.patch

 * buildTcltk -> Compilacion exitosa, pero dentro del registro se encontro que falta el siguiente archivo /ACS/ExtProd/PRODUCTS/tcltk/TclTk8.5.15-Linux-2.6.32-642.4.2.el6.i686-NO_MSQL

              -> AltKeyInDialog AmpMenuArgs AmpWidget ButtonAutoInvoke ButtonDown ButtonEnter ButtonInvoke ButtonLeave ButtonUp CancelRepeat CheckEnter CheckInvoke CheckLeave CheckRadioInvoke EntryAutoScan EntryBackspace EntryButton1 EntryClosestGap EntryGetSelection EntryInsert EntryKeySelect EntryMouseSelect EntryNextWord EntryPaste EntryPreviousWord EntryScanDrag EntryScanMark EntrySeeInsert EntrySetCursor EntryTranspose EventMotifBindings FindAltKeyTarget FirstMenu GenerateMenuSelect GetSelection ListboxAutoScan ListboxBeginExtend ListboxBeginSelect ListboxBeginToggle ListboxCancel ListboxDataExtend ListboxExtendUpDown ListboxMotion ListboxSelectAll ListboxUpDown MbButtonUp MbEnter MbLeave MbMotion MbPost MenuButtonDown MenuDownArrow MenuEscape MenuFind MenuFindName MenuFirstEntry MenuInvoke MenuLeave MenuLeftArrow MenuMotion MenuNextEntry MenuNextMenu MenuRightArrow MenuUnpost MenuUpArrow PlaceWindow PostOverPoint RestoreFocusGrab RestoreOldGrab SaveGrabInfo ScaleActivate ScaleButton2Down ScaleButtonDown ScaleControlPress ScaleDrag ScaleEndDrag ScaleIncrement ScreenChanged ScrollButton2Down ScrollButtonDown ScrollButtonUp ScrollByPages ScrollByUnits ScrollDrag ScrollEndDrag ScrollSelect ScrollStartDrag ScrollToPos ScrollTopBottom SetAmpText SetFocusGrab SourceLibFile TabToWindow TextAnchor TextAutoScan TextButton1 TextClosestGap TextCursorInSelection TextInsert TextKeyExtend TextKeySelect TextNextPara TextNextPos TextNextWord TextPasteSelection TextPrevPara TextPrevPos TextResetAnchor TextScanDrag TextScanMark TextScrollPages TextSelectTo TextSetCursor TextTranspose TextUpDownLine TraverseToMenu TraverseWithinMenu UnderlineAmpersand button canvas checkbutton entry frame label labelframe listbox mc mcmax mcmaxamp menubutton message panedwindow pkgconfig radiobutton scale scrollbar spinbox text toplevel
 FAILED

             ->> AltKeyInDialog AmpMenuArgs AmpWidget ButtonAutoInvoke ButtonDown ButtonEnter ButtonInvoke ButtonLeave ButtonUp CancelRepeat CheckEnter CheckInvoke CheckLeave CheckRadioInvoke EntryAutoScan EntryBackspace EntryButton1 EntryClosestGap EntryGetSelection EntryInsert EntryKeySelect EntryMouseSelect EntryNextWord EntryPaste EntryPreviousWord EntryScanDrag EntryScanMark EntrySeeInsert EntrySetCursor EntryTranspose EventMotifBindings FindAltKeyTarget FirstMenu GenerateMenuSelect GetSelection ListboxAutoScan ListboxBeginExtend ListboxBeginSelect ListboxBeginToggle ListboxCancel ListboxDataExtend ListboxExtendUpDown ListboxMotion ListboxSelectAll ListboxUpDown MbButtonUp MbEnter MbLeave MbMotion MbPost MenuButtonDown MenuDownArrow MenuEscape MenuFind MenuFindName MenuFirstEntry MenuInvoke MenuLeave MenuLeftArrow MenuMotion MenuNextEntry MenuNextMenu MenuRightArrow MenuUnpost MenuUpArrow PlaceWindow PostOverPoint RestoreFocusGrab RestoreOldGrab SaveGrabInfo ScaleActivate ScaleButton2Down ScaleButtonDown ScaleControlPress ScaleDrag ScaleEndDrag ScaleIncrement ScreenChanged ScrollButton2Down ScrollButtonDown ScrollButtonUp ScrollByPages ScrollByUnits ScrollDrag ScrollEndDrag ScrollSelect ScrollStartDrag ScrollToPos ScrollTopBottom SetAmpText SetFocusGrab SourceLibFile TabToWindow TextAnchor TextAutoScan TextButton1 TextClosestGap TextCursorInSelection TextInsert TextKeyExtend TextKeySelect TextNextPara TextNextPos TextNextWord TextPasteSelection TextPrevPara TextPrevPos TextResetAnchor TextScanDrag TextScanMark TextScrollPages TextSelectTo TextSetCursor TextTranspose TextUpDownLine TraverseToMenu TraverseWithinMenu UnderlineAmpersand button canvas checkbutton entry frame label labelframe listbox mc mcmax mcmaxamp menubutton message panedwindow pkgconfig radiobutton scale scrollbar spinbox text toplevel
 FAILED





