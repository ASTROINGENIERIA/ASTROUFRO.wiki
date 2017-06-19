**Relator** : TZU-CHIANG CHEN

**Fecha** : 07.06.2017 de 08:30 a 13:00 hrs.

**Lugar** : Laboratorio 100 - Departamento de Computación e Informática - Universidad de La Frontera

**Participantes**

* NELSON PATRICIO LEPIQUEO LEPIQUEO
* SEBASTIAN ANDRES CARRASCO SEGUEL
* JOSE MANUEL MARTINEZ LAVADOS
* MARCO ANTONIO HERNAN REYES TORRES
* ALBERTO EDUARDO PAILLAO FARIAS
* MATIAS IGNACIO PASMIÑO ANDRADE
* MAURICIO JESUS ANGULO KRAUSS
* CARLOS FELIPE SEPULVEDA FIGUEROA
* IVÁN ANTONIO ABURTO DÍAZ
* HEBER NACOR ARRATIA FUENTES
* PATRICIO GALEAS ECHEVERRÍA

**Recursos Digitales**:
* Presentación (PPT)

  * [02 - ACS Compoent-Container](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/documentation/wiki-acs-ufro/sesion-tzu/02-%20ACS%20-%20Component-Container.pdf)


  * [07 - ACS Database Configuration](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/documentation/wiki-acs-ufro/sesion-tzu/07-_ACS_-_Configuration_Database.pdf)


  * [09 - ACS Logging and Error Systems](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/documentation/wiki-acs-ufro/sesion-tzu/09-_ACS_-_Logging_and_Error_Systems.pdf)


## Resumen de Temas Tratados
# Base de Datos de ACS (CDB)
* Variables de Entorno : 
  * $ACS_CDB
  * $ACSROOT/idl/HelloDemo
* Commando `cdbRead` : Muestra contenido de la CDB
* JDAL : comando `ps aux | grep jDAL` imprime los valores de la IP, el puerto (entre otros)
* Commando `acsStatus` : Muestra los contenedores activos (entre otras cosas)
* $ACS_CDB/CDB/alma : Se encuentran todos los atributos y características estándar de los componentes en archivos .xml

## Conclusiones
* Resulta fundamental detener correctamente los servicios de ACS, de lo contrario permanecen en el sistema instancias que interfieren con futuros intentos de iniciar el sistema, se puede leer el log de ACS, o dirigirse a la carpeta /alma/ACS-FEB2017/acsdata/tmp para verificar la existencia previa de instancias. Para limpiar estas se recomienda usar el comando killACS.
* En la ruta $ACS_CDB/CDB/alma es posible definir algunos valores como max_value, min value, etc. de los módulos creados, el sistema interpretara e implementara automáticamente un sistema de alarma considerando dichos valores, para ello solo es necesario que los archivos y carpetas tengan el mismo nombre que el modulo desarrollado.
