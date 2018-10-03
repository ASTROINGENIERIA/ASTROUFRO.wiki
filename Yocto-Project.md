# ¿Que es Yocto?
Yocto es un proyecto auspiciado por la Linux Foundation, y provee herramientas, procesos, plantillas y métodos, para que desarrolladores puedan crear y desplegar productos de software para sistemas embebidos como el Raspberry Pi, Beagleboard, Nitrogen6x, SAMA5D3, Olinuxino, etc, o para QEMU.
Yocto posee 2 componentes principales:
* Poky: el sistema de compilación (the reference distribution).
* BitBake: el scheduler (basado en la distribución Gentoo)

Se estableció que el Proyecto Yocto y el proyecto OpenEmbedded se coordinarían para realizar un conjunto basico (core) de paquetes de metadata llamado **OE-Core**, que combina lo mejor de Poky y OpenEmbedded con un incremento en el uso de layers para componentes adicionales.

# El Sistema de Compilación (build system)
El sistema de compilación de Yocto permite:
* Compilar aplicaciones en forma standard o por compilación cruzada.
* Empaquetar aplicaciones (package)
* Probar los binarios y la compatibilidad del ecosistema
* Desplegar (deploy) las imágenes generadas.

Para ejecutar estas tareas existen varias herramientas:
* Buildroot (http://buildroot.uclibc.org)
* LTIB (http://ltib.org)
* OpenWRT (https://openwrt.org)
* Yocto/OpenEmbedded (https://www.yctoproject.org)

Por ejemplo, Buildroot sorresponde a un conjunt de makefiles para la generación automática de sistemas embebidos. Este soporta la compilación: del bootloader (U-Boot, por ejemplo), kernel (zImage o bzImage), y controles básicos  por medio de BusyBox y otras aplicaciones externas. Buildroot trabaja con en varias arquitecturas, como ARM, x86, y MIPS. Para más información consultar en https://buildroot.org/docs.html

Buildroot es un approach mucho más simple que los que usa Yocto, debido a que Buildroot esta orientado a la generación de firmware, mientras que Yocto/OpenEmbedded se orienta a generar distribuciones.

Los Componentes Básicos (core) de Yocto
Los componentes básicos del proyecto Yocto son:
* BitBake
* OpenEmbedded-Core
* Poky
* El layer BSP (meta-raspberry, meta-fsl-arm, meta-ti, meta-intel, meta-sunxi, etc.)

La imagen siguiente muestra todos los layers utilizados en Yocto.
![yocto-layers](https://github.com/ASTROINGENIERIA/ASTROUFRO/blob/master/images/yocto-layers.png)