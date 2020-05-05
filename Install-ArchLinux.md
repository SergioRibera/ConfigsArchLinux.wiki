# Installation Arch Linux wiki!

Cargamos el teclado en español para trabajar más cómodos con: `loadkeys es`
***
Comenzamos con la configuración de las particiones de disco con la herramienta de consola: `cfdisk`.

Seleccionamos la opción `dos` y configuramos nuestras particiones de la siguiente manera donde `sda1` es booteable, `sda2` es swap (memoria virtual de ram, es decir que cuando fisicamente se quede sin memoria ocupará esta memoria virtual) y `sda3` nuestro almacenamiento personal
* `dos`
	* `/dev/sda1		1G	Boot`
	* `/dev/sda2		2G	swap`
	* `/dev/sda3  	        Free Space`

Cuando tengamos las configuraciones listas, procedemos a escribir los cambios con: `Write`, aceptamos escribiendo `yes`
y por último precionamos `Quit` para salir y continuar.


Luego Procedemos a establecer el sistema de archivos para cada partición:

`mkfs.ext4 /dev/sda1`  Sistema de archivos para la particion booteable

`mkswap /dev/sda2`  Declaramos el uso de una particion swap

`swapon /dev/sda2`  Hacemos uso de la particion swap

`mkfs.ext4 /dev/sda3`   Sistema de archivos para la particion de archivos del usuario

`mount /dev/sda3 /mnt`   Montamos temporalmente la particion 3

Creamos las carpetas necesarias

`mkdir /mnt/boot /mnt/var /mnt/home`

Montamos la partición booteable

`mount /dev/sda1 /mnt/boot`

Probamos la conexion a internet (si no muestra ningun error, todo está bien)

`ping -c 3 www.google.com`


Instalamos el sistema linux basico

`pacstrap /mnt base linux linux-firmware`

Instalamos el bootloader grub

`pacstrap /mnt grub-bios`

Generamos el sistema de archivos fstab

`genfstab -p /mnt >> /mnt/etc/fstab`

Accedemos como usuario en la ruta montada

`arch-chroot /mnt /bin/bash`

Instalamos nano (editor de texto manejado por consola) en caso de no tenerlo

`pacman -S nano`

***
### Nota: para saber que colocar en esta parte, seguir este ejemplo: `<idioma>_<territorio>.<codeset>`
### En mi caso sería `es_BO.UTF-8`
***

Y editamos el siguiente archivo:
* `nano /etc/locale.gen`

        * El cual debe quedar así: `LANG=<idioma>_<territorio>.<codeset>`
        * `ctrl + o`    Guardamos el archivo
        * `ctrl + x`    Salimos del editor nano

Generamos la coniguracion de localización:

`locale-gen`

Terminamos de configurar la localización:

`echo LANG=<idioma>_<territorio>.<codeset> >> /etc/locale.conf`

Exportamos la configuración:

`export LANG=<idioma>_<territorio>.<codeset>`

Eliminamos cualquier antecedente de configuración de tiempo local:

`rm -rf /etc/localtime`

Establecemos una configuración de tiempo local (para la hora), consulta aquí la ruta de la carpeta a colocar

### Nota: donde ..... es una carpeta que corresponde a tu zona horaria, revisar aquí https://www.archlinux.org/packages/core/x86_64/tzdata/files/

`ln -s /usr/share/zoneinfo..... /etc/localtime`

Asignamos un nombre a la maquina (reemplazamos MACHINE_NAME por el nombre que deseamos)

`echo MACHINE_NAME > /etc/hostname`

Instalamos el paquete `dhcpcd`

`pacman -S dhcpcd`

Activamos el servicio del paquete `dhcpcd`

`systemctl enable dhcpcd.service`

Establecemos una contraseña para el usuario root (escribir dos veces la contraseña y recordar bien)

`passwd root`

***
# Add User

## Esta parte es opcional, solo si se desea otro usuario diferete de `root`

Agregamos un usario al grupo de usuarios (reemplazar USER por el nombre de usuario que se desea agregar, no debe contener espacios)

`useradd -m -g users -G wheel -s /bin/bash USER`

Asignamos una contraseña para ese usuario, nuevamente reemplazamos USER

`passwd USER`

Seguido editamos el archivo `sudoers` para asignarle permisos root al nuevo usuario creado

* `nano /etc/sudoers`
	* `root ALL=(ALL) ALL`     Buscamos la linea que contenga estos comandos y borramos el `#`
	* `USER ALL=(ALL) ALL`     Nuevamente reemplazamos USER para darle permisos root
***
# Continue Install

Instalamos el bootloader

`grub-install /dev/sda`

Generamos la configuracion del bootloader

`grub-mkconfig -o /boot/grub/grub.cfg`

Indicamos el kernel de carga inicial

`mkinitcpio -p linux`

Instalamos el paquete de network manager para tener internet una vez retirado el disco que contiene la iso de Archlinux

`pacman -S networkmanager`

Activamos el servicio (si, conservando las mayúsculas)

`systemctl enable NetworkManager`

Instalamos el paquete `sudo` para no tener problemas más adelante

`pacman -S sudo`

Salimos del modo `arch-chroot`

`exit`

Desmontamos las direcciones del mnt porque ya no hacen falta

`umount /mnt/boot`

`umount /mnt`

Reiniciamos el sistema y nos logueamos con el usuario root o el usuario creado (en caso de haber creado uno)

`reboot`

Y listo, archlinux instalado correctamente

***

# Instalar un entorno gráfico

Esta parte de aquí es opcional ya que hasta aquí ya está instalado ArchLinux.

`sudo pacman -S xorg`

[Instalar un login visual](https://github.com/SergioRibera/ConfigsArchLinux/wiki/Install-Visual-Login)

[Instalar QTile (Administrador de ventanas)](https://github.com/SergioRibera/ConfigsArchLinux/wiki/Install-QTile)

[Custom Console Message](https://github.com/SergioRibera/ConfigsArchLinux/wiki/Custom-Init-Console)

[Configuraciones Extras (Keyboard)](https://github.com/SergioRibera/ConfigsArchLinux/wiki/Extra-Settings-(Keyboard,-VMware))