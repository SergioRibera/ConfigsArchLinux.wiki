# Mostrando el archey3 de Bienvenida

Iniciamos la maquina como siempre y ejecutamos el terminal (en caso de ya tener un entorno gráfico).

Primero nos ubicamos en el directorio base:

`cd ~`

Luego procedemos a crear o editar el archivo `.bashrc`:

`nano .bashrc`

El cual nos debe quedar exactamente así:

`# ~/.bashrc`

`[[ $- != *i* ]] && return`

`alias ls='ls --color=auto'`

`archey3`

`PS1='\[\033[01;32m\]\u@\h\[\033[0;37m\]:\w\$ '`
