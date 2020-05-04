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

`mkfs.ext4 /dev/sda1`

`mkswap /dev/sda2`

`swapon /dev/sda2`

`mkfs.ext4 /dev/sda3`
***
`mount /dev/sda3 /mnt`
***
`mkdir /mnt/boot /mnt/var /mnt/home`
***
`mount /dev/sda1 /mnt/boot`
***
`ping -c 3 www.google.com`
***
`pacstrap /mnt base linux linux-firmware`
***
`pacman -Syu`
***
`pacstrap /mnt grub-bios`
***
`genfstab -p /mnt >> /mnt/etc/fstab`
***
`arch-chroot /mnt /bin/bash`
***
`pacman -S nano`
***
* `nano /etc/locale.gen`
	* `configure Languaje, Example.- LANG=es_BO.UTF-8`
	
	* `ctrl + o`
	* `ctrl + x`
`locale-gen`
***
`echo LANG=es_BO.UTF-8 >> /etc/locale.conf`
***
`export LANG=es_BO.UTF-8`
***
`rm -rf /etc/localtime`
***
`ln -s /usr/share/zoneinfo/America/La_Paz /etc/localtime`
***
`echo SergioRibera > /etc/hostname`
***
`pacman -S dhcpcd`
***
`systemctl enable dhcpcd.service`
***
`passwd root`
***
# Add User
`useradd -m -g users -G wheel -s /bin/bash sergioribera`
***
`passwd sergioribera`
***
* `nano /etc/sudoers`
	* `root ALL=(ALL) ALL`
	* `sergioribera ALL=(ALL) ALL`
# Continue Install
`grub-install /dev/sda`
***
`grub-mkconfig -o /boot/grub/grub.cfg`
***
`mkinitcpio -p linux`

`pacman -S networkmanager`

`systemctl enable NetworkManager`

`pacman -S sudo`

***
`exit`
***
`umount /mnt/boot`
***
`umount /mnt`
***
`reboot`

# Instalar un entorno gráfico

Esta parte de aquí es opcional ya que hasta aquí ya está instalado ArchLinux.

`sudo pacman -S xorg`

[Instalar un auto loader de escritorio visual](https://github.com/SergioRibera/ConfigsArchLinux/wiki/Install-Visual-Login)

[Instalar QTile (Administrador de ventanas)](https://github.com/SergioRibera/ConfigsArchLinux/wiki/Install-QTile)

[Custom Console Message](https://github.com/SergioRibera/ConfigsArchLinux/wiki/Custom-Init-Console)