# ¿Que es Yocto?
Yocto es un proyecto auspiciado por la Linux Foundation, y provee herramientas, procesos, plantillas y métodos, para que desarrolladores puedan crear y desplegar productos de software para sistemas embebidos como el Raspberry Pi, Beagleboard, Nitrogen6x, SAMA5D3, Olinuxino, etc, o para QEMU.
Yocto posee 2 componentes principales:
* Poky: el sistema de compilación (the reference distribution).
* BitBake: el scheduler (basado en la distribución Gentoo)

Se estableció que el Proyecto Yocto y el proyecto OpenEmbedded se coordinarían para realizar un conjunto basico (core) de paquetes de metadata llamado **OE-Core**, que combina lo mejor de Poky y OpenEmbedded con un incremento en el uso de layers para componentes adicionales.

# El Sistema de Compilación (build system)
El sistema de compilación de Yocto permite:
* Compilar aplicaciones en forma standard o utilizando compilación cruzada.
