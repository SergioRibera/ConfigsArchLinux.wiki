# Configure Keyboard

Para esto usaremos `localectl` tal como se muestra en el video https://www.youtube.com/watch?v=xMZjdljLs04

En mi caso el comando queda así 

`localectl set-x11-keymap latam genius deadtilde`
***
# Configure VMWare
`pacman -Sy open-vm-tools`

`pacman -Sy xf86-video-vmware`

`pacman -Sy xf86-input-vmmouse`

`systemctl enable vmtoolsd.service`

`reboot`

De cualquier manera, como sea posible hay que editar o crear el archivo
`/etc/gdm/custom.conf`

con el siguiente contenido:


***
[daemon]

WaylandEnable=false

[security]

[xdmcp]

[chooser]

[debug]

#Enable=true
***

guardamos y apagamos la maquina, luego volvemos a iniciar

`poweroff`
