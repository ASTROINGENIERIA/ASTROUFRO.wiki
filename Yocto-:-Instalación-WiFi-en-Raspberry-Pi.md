# Requisitos
* Se da por hecho que tenemos una imagen "base" para el Raspberry Pi (`core-image-base`), que contiene los paquetes básicos para la WiFi. La imagen "mínima" no posee estos paquetes.

# Configuración
* Verificar que esta cargado el driver de la tarjeta WiFi : (preguntar a Raphael)
* Respaldar el archivo de configuración anterior : `$ mv /etc/wpa_supplicant.conf /etc/wpa_supplicant.conf.old`
* Generar el archivo de configuración para establecer la conexión : 
`$ wpa_passphrase mySSID myPassphrase > /etc/wpa_supplicant.conf`
* Desconectar la tarjeta: `ifdown wlan0`
* Reconectar con la nueva configuración: `ifup wlan0`
* Verificar conexión : `iwconfig`
* Para dejar permanente en `/etc/network/interfaces` agregar en `auto` la `wlan0`