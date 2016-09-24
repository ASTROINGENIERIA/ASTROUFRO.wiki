# **Instalacion de "ACS for Dummies"**

En el presente documento se describen los pasos necesarios para poder llevar a cabo la instalacion de Alma Common Software (ACS) en un equipo portatil. En una primera instancia se detallaran las caracteristicas del equipo utilizado para la instalacion, y posteriormente se describira el paso a paso de la misma.

## Caracteristicas del equipo
 * Procesador: Intel i3 de tercera generacion con dos nucleos y cuatro hilos (2,4 GHz por nucleo).
 * Ram: 4 GB DDR3.
 * Disco Duro: 500 GB normal.
 * Sistema Operativo: CentOS 6.8 con arquitectura de 32 bits (i386) descargable desde > ftp://ftp.inf.utfsm.cl/pub/Linux/CentOS/6.8/isos/i386/CentOS-6.8-i386-LiveCD.iso .

## Conocimientos previos a la instalacion
 * En caso de no utilizar el usuario root, es necesario que el usuario que se este utilizando tenga permisos de super usuario, por lo que es necesario modificar el archivo ubicado en `/etc/sudoers` con cualquier editor de texto plano (vim, nano, gedit, etc) y añadir debajo de la definicion del usuario root el usuario en cuestion añadiendo exactamente los mismos atributos que el usuario root posee, con esto, el usuario utilizado en cuestion podra realizar cualquier tarea que necesite de un super usuario (dentro de ellas la instalacion de paquetes, necesaria para el siguiente paso).

## Instalacion de ACS
### Instalacion de las dependencias
 * Nombre del paquete: ksh  (`sudo yum install ksh`)
 * Nombre del paquete: blas-devel (`sudo yum install blas-devel`)
 * Nombre del paquete: expat-devel (`sudo yum install expat-devel`)
 * Nombre del paquete: jdk-1.7.0 (`sudo yum install  `) ?????
 * Nombre del paquete: gcc (Este paquete ya se encuentra instalado)
 * Nombre del paquete: gcc-g++ (`sudo yum install gcc-c++`) 
 * Nombre del paquete: make (Este paquete ya se encuentra instalado)
 * Nombre del paquete: byacc (`sudo yum install byacc `)
 * Nombre del paquete: gcc-fortran (Este paquete ya se encuentra instalado)
 * Nombre del paquete: patch (`sudo yum install patch `)
 * Nombre del paquete: vim (Este paquete ya se encuentra instalado)
 * Nombre del paquete: cvs (`sudo yum install cvs `)
 * Nombre del paquete: subversion (`sudo yum install subversion `)
 * Nombre del paquete: openssh (`sudo yum install openssh `)
 * Nombre del paquete: git (`sudo yum install git `)
 * Nombre del paquete: libX11-devel (`sudo yum install libX11-devel `)
 * Nombre del paquete: libncurses-devel (`sudo yum install ncurses-devel `)
 * Nombre del paquete: libncursesw-devel (Este paquete ya se encuentra instalado)
 * Nombre del paquete: readline (Este paquete ya se encuentra instalado)
 * Nombre del paquete: libgdbm-devel (`sudo yum install gdbm-devel `)
 * Nombre del paquete: libbz2-devel (`sudo yum install bzip2-devel `)
 * Nombre del paquete: zlib-devel  (`sudo yum install zlib-devel `)
 * Nombre del paquete: libsqllite3-devel  (`sudo yum install sqlite-devel `)
 * Nombre del paquete: openssl-devel (`sudo yum install openssl-devel `)
 * Nombre del paquete: gdbm (`sudo yum install gdbm `)
 * Nombre del paquete:  (`sudo yum install  `)
 * Nombre del paquete:  (`sudo yum install  `)
 * Nombre del paquete:  (`sudo yum install  `)
 * Nombre del paquete:  (`sudo yum install  `)
 * Nombre del paquete:  (`sudo yum install  `)
 * Nombre del paquete:  (`sudo yum install  `)
 * Nombre del paquete:  (`sudo yum install  `)
 * Nombre del paquete:  (`sudo yum install  `)
 * Nombre del paquete:  (`sudo yum install  `)



### Copia del codigo fuente
En una primera instancia, necesitamos 

