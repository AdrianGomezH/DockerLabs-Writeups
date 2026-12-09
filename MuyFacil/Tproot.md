Encendemos la máquina

<img src="./media/Tproot_img/image.png" style="width:6.26042in;height:3.66667in" />

Escaneamos puertos y versiones de los servicios

<img src="./media/Tproot_img/image2.png"
style="width:6.26042in;height:1.83333in" />

La página web del puerto 80 es una página default de Apache2 y en el
código fuente tampoco hemos encontrado nada interesante.

<img src="./media/Tproot_img/image3.png"
style="width:6.26042in;height:5.85417in" />

Lo siguiente será analizar las versiones de los servicios para buscar
exploits, lo haremos abriendo la consola de metasploit con el comando
**msfconsole**

<img src="./media/Tproot_img/image5.png" style="width:6.23004in;height:5.98in" />

Aquí pondremos **search vsftpd 2.3.4** para buscar si esa versión tiene
algún tipo de vulnerabilidad

<img src="./media/Tproot_img/image6.png"
style="width:6.26042in;height:1.73958in" />

Vemos que ha encontrado uno, pondremos **use 0** y especificaremos los
parametros que nos pida el exploit con el comando **options**

<img src="./media/Tproot_img/image7.png"
style="width:6.26042in;height:2.97917in" />

Aqui podemos ver los unicos parametros requeridos son el RHOSTS y RPORT
asi que los ponemos e iniciamos el exploit poniendo el comando
**exploit** y nos deberia generar una shell donde podremos ejecutar
comandos y comprobar si somos root o no.

<img src="./media/Tproot_img/image8.png"
style="width:6.26042in;height:2.10417in" />

Ahora ya somos root y podemos dar por finalizado el laboratorio.
