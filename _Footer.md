ASTROUFRO - Grupo de AstroIngeniería de la Universidad de La Frontera
# Pre requisitos
### Estacion de trabajo: 
 * Ubuntu 14.04 (LTS) x64
 * 90GB espacio libre en disco duro (particion /home)
 * 8GB ram
 * Se trabajará desde la terminal del sistema operativo

### Controlador de versiones GIT
 Comprobar su instalación:
 * $git --version

 De lo contrario ejecutar:
 * $sudo apt-get update
 * $sudo apt-get install git
### Packages necesarios 
 * $sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath
# Crear la imagen
### Clonar respositorio Poky (rama master)
 * $git clone git://git.yoctoproject.org/poky
