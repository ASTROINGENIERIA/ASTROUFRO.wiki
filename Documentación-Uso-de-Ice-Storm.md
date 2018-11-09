# Uso de IceStorm

## Entendiendo el Patrón de Diseño Publish-Subscribers.
Lo primero es entender como funciona el patrón de desiño publisher-subscribers, básicamente consiste en que alguien que envía notificaciones (publisher) y hay otros objetos que las reciben (subscribers).


![](https://cdn-images-1.medium.com/max/1600/1*-GHFC93E4ODwNc98IE5_vA.gif)

_Fig. 1 Patrón de diseño Publish-Subscribers._


![](https://doc.zeroc.com/ice/files/3.7/14026864/15073635/1/1434974606000/Weather_monitoring_application_using_IceStorm.gif)

_Fig. 2 A weather monitoring application using IceStorm._

_(Link: https://doc.zeroc.com/ice/3.7/ice-services/icestorm)_

Como se puede ver en la Fig. 2, que es una imagen tomada de la documentación oficial de IceStorm, se puede ver como se replica el patrón de diseño Publisher-Subscriber.

## Entendiendo funcionamiento de IceStorm

Para comprender mejor el funcionamiento de IceStorm trabajaremos con el ejemplo del reloj descrito en su repositorio oficial: https://github.com/zeroc-ice/ice-demos/tree/3.7/python/IceStorm/clock

## Lo primero es iniciar el servicio de IceStorm.

_icebox --Ice.Config=config.icebox_

Esta configuración asume que aquí hay un subdirectorio llamado db en el directorio de trabajo.

En una terminal separada se ejecuta el subcriber quien recibe los datos del publisher a través del IceStorm:

_python subscriber.py_

Y en otra ventana se ejecuta el publisher quien genera los datos y los envía a IceStorm:

_python publisher.py_

Mientras el publisher continua ejecutándose , el mensaje "tick" será mostrado en la ventana del subscriptor.








