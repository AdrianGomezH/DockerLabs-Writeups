Empezamos iniciando la máquina vulnerable.

<img src="./media/image.png" style="width:6.26042in;height:1.13542in" />

Escaneamos puertos y versiones.

<img src="./media/image2.png"
style="width:6.26042in;height:1.84375in" />

Vamos a la página web, pero nos encontramos una página vacía. Al ver el
código fuente encontramos un comentario que menciona dos posibles
usuarios.

<img src="./media/image3.png"
style="width:6.26042in;height:1.21875in" />

Vamos a utilizar los usuarios con hydra.

Solo hemos encontrado contraseña para el usuario camilo, vamos a entrar
a ver que decia ese correo importante.

<img src="./media/image5.png"
style="width:6.26042in;height:1.91667in" />

Entramos y vemos que camilo no puede usar sudo así que lo más probable
es que tengamos que buscar información para entrar como Juan y él
seguramente si tenga permisos de super usuario.

<img src="./media/image6.png"
style="width:6.26042in;height:2.02083in" />

Llegamos hasta la carpeta /var/mail/camilo donde encontramos el correo
de juan a camilo

En el correo juan deja su contraseña, la cual vamos a usar ahora mismo
para entrar en su usuario.

<img src="./media/image8.png"
style="width:6.26042in;height:1.85417in" />

Cambiamos al usuario juan y efectivamente el sí que puede ejecutar
comandos con sudo como root, en este caso ruby, nos vamos a GTFOBins
para ver como escalar privilegios con ruby.

<img src="./media/image9.png"
style="width:6.26042in;height:1.94792in" />

Ahora que ya tenemos el comando para escalar privilegios vamos a sacar
la shell de root.

<img src="./media/imagea.png"
style="width:6.05293in;height:1.81275in" />

Y ya tenemos permisos de root y la máquina quedaría comprometida.
