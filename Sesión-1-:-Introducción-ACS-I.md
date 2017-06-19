**Relator** : SEBASTIÁN CORNEJO

**Fecha** : 01.06.2017 de 08:30 a 13:00 hrs.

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
  * [01 - Introduction](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/documentation/wiki-acs-ufro/sesion-sebastian/01-_ACS_-_Introduction-RSO.pdf)

  * [02 - Component-Container](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/documentation/wiki-acs-ufro/sesion-sebastian/02-%20ACS%20-%20Component-Container.pdf)


  * [03 - ACS Funtionality](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/documentation/wiki-acs-ufro/sesion-sebastian/03-_ACS_-_A_walk_through_ACS_functionality.pdf)


  * [05 - ACS Life Cycle](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/documentation/wiki-acs-ufro/sesion-sebastian/05-_ACS_-_Project_Lifecycle.pdf)


  * [06 - ACS Software Engineering Basics](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/documentation/wiki-acs-ufro/sesion-sebastian/06-_ACS_-_Software_Engineering_Basics.pdf)	


  * [07 - ACS Database Configuration](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/documentation/wiki-acs-ufro/sesion-sebastian/07-_ACS_-_Configuration_Database.pdf)	


  * [08 - ACS Test Driven Development](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/documentation/wiki-acs-ufro/sesion-sebastian/08-_ACS_-_Test_Driven_Development.pdf)	


  * [09 - ACS Logging and Error Systems](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/documentation/wiki-acs-ufro/sesion-sebastian/09-_ACS_-_Logging_and_Error_Systems.pdf)

* VirtualBox image de ACS : ...link
* [Modelo de Antena ALMA](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/documentation/wiki-acs-ufro/ModeloAntenaALMA.pdf) ([...más modelos](http://www.nro.nao.ac.jp/en/gallery/))

***


## Resumen de Temas Tratados

* ACS maneja un modelo de desarrollo del tipo Container/Component.
* ACS se compone de diferentes sistemas
  * CDB : Base de datos de configuración de ACS
  * Manager : Controla toda la gestión y comunicación de los componentes definidos en ACS.
* ACS proporciona por defecto ciertos servicios disponibles en cada contenedor, entre los que destacan: sistema de alarmas, logs, etc.
* ACS tiene una serie de herramientas:
  * ACS Command Center : `acscommandcenter` Es la interfaz general de ACS que permite entre otras cosas: levantar ACS, levantar contenedores, etc.
  * Object Explorer : `objexp` Permite visualizar los Componentes y su funcionalidad definidos en la base de datos (CDB) de ACS. 
  * JLog : `jlog` Permite visualizar el historial de los Logs generados por ACS.
  * CDB Browser : `cdbBrowser` Permite visualizar las configuración de la base de datos (CDB) de ACS.
  * `getTemplateForCoding` Permite generar el archivo _makefile_ para compilar un nuevo componente

## Conclusiones
