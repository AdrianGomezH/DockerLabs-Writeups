Encendemos la máquina

<img src="./media/Breakmyssh_img/image9.png" style="width:6.26042in;height:1.40625in" />

Escaneamos puertos y versiones de los servicios activos

<img src="./media/Breakmyssh_img/image10.png"
style="width:6.26042in;height:1.58333in" />

Vemos que solo tiene el puerto 22 abierto, no hay página web de donde
sacar información, podemos ver que la versión del servicio ssh tiene una
vulnerabilidad de enumeración de usuarios, pero antes de descargar
ningún exploit voy a probar con el usuario que sabemos que siempre
existe, root, a ver si por alguna casualidad su contraseña es
crackeable.

Sorprendentemente la contraseña del root era muy fácil de crackear y no
hemos necesitado usar ningún exploit, si el root no fuera de tan fácil
acceso hubiéramos tenido que descargar el exploit, usarlo, sacar un
usuario, crackear su contraseña, conectarnos y escalar privilegios hasta
llegar a root.

<img src="./media/Breakmyssh_img/image11.png" style="width:6.26042in;height:2.875in" />

Y así tan simple ya hemos comprometido la máquina.
