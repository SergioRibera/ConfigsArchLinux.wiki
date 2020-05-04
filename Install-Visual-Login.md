Para continuar debes saber que antes debes tener un entorno de escritorio gráfico, como por ejemplo [QTile](https://github.com/SergioRibera/ConfigsArchLinux/wiki/Install-QTile).

Antes de continuar debes saber que debes desactivar cualquier otro Administrador de login con el siguiente comando:

`systemctl disable NOMBRE_DE_PACKEQUETE.service`  en donde `NOMBRE_DE_PAQUETE` es el nombre del administrador que deseas desactivar, por ejemplo `lightdm`.

# Install Lightdm

`sudo pacman -S lightdm`

`sudo pacman -S lightdm-gtk-greeter lightdm-gtk-greeter-settings`

`systemctl enable lightdm.service`

`systemctl start lightdm.service`

`reboot`

***