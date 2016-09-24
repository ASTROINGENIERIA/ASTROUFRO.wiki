# **Instalacion de "ACS for Dummies"**

En el presente documento se describen los pasos necesarios para poder llevar a cabo la instalacion de Alma Common Software (ACS) en un equipo portatil. En una primera instancia se detallaran las caracteristicas del equipo utilizado para la instalacion, y posteriormente se describira el paso a paso de la misma.

## Caracteristicas del equipo
 * Procesador: Intel i3 de tercera generacion con dos nucleos y cuatro hilos (2,4 GHz por nucleo).
 * Ram: 4 GB DDR3.
 * Disco Duro: 500 GB normal.
 * Sistema Operativo: CentOS 6.8 con arquitectura de 32 bits (i386) descargable desde > ftp://ftp.inf.utfsm.cl/pub/Linux/CentOS/6.8/isos/i386/CentOS-6.8-i386-LiveCD.iso .

## Conocimientos previos a la instalacion
 * En caso de no utilizar el usuario root, es necesario que el usuario que se este utilizando tenga permisos de super usuario, por lo que es necesario modificar el archivo ubicado en `/etc/sudoers` con cualquier editor de texto plano (vim, nano, gedit, etc) y añadir debajo de la definicion del usuario root el usuario en cuestion añadiendo exactamente los mismos atributos que el usuario root posee, con esto, el usuario utilizado en cuestion podra realizar cualquier tarea que necesite de un super usuario (dentro de ellas la instalacion de paquetes, necesaria para el siguiente paso).

