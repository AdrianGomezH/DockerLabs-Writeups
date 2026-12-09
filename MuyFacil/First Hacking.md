Primero de todo abrimos la máquina virtual en una terminal a parte y una
vez iniciada comenzaremos la fase de reconocimiento.

<img src="./media/FirstHacking_img/image.png" style="width:6.26042in;height:3.72917in" />

Empezaremos escaneando los puertos y servicios de la máquina vulnerable.

<img src="./media/FirstHacking_img/image2.png"
style="width:6.26042in;height:3.41667in" />Vemos que solo está abierto
el puerto 21 con el servicio ftp corriendo en la versión vsftpd 2.3.4.

Investigando un poco esa versión con la herramienta **searchsploit**
podemos buscar vulnerabilidades de esa versión.

<img src="./media/FirstHacking_img/image3.png"
style="width:6.26042in;height:0.94792in" />

Vemos que existen 2 códigos de backdoor para esta versión de ftp.

Vamos a abrir la consola de metasploit para la explotación de la
vulnerabilidad, abriremos la consola con **msfconsole**.

<img src="./media/FirstHacking_img/image4.png"
style="width:6.26042in;height:4.63542in" />

Una vez dentro de la consola buscaremos el exploit con el comando:

**search exploit vsftpd**

<img src="./media/FirstHacking_img/image5.png"
style="width:6.26042in;height:1.16667in" />

Como nos dice abajo, para interactuar con un exploit tenemos que poner
el id entonces ponemos **use 0**

<img src="./media/FirstHacking_img/image6.png"
style="width:5.01112in;height:0.66676in" />

Ahora tenemos que configurar a quien queremos hacerle el exploit,
tendremos que poner el siguiente comando:

**set RHOSTS 172.17.0.2**

<img src="./media/FirstHacking_img/image7.png"
style="width:6.59467in;height:0.57892in" />

Y ahora por último toca lanzar el exploit con el comando **exploit** y
en la shell que se nos generará podremos probar el comando **whoami**
para comprobar que somos root.

<img src="./media/FirstHacking_img/image8.png" style="width:6.26042in;height:1.625in" />

Y con esto ya tendríamos la máquina comprometida.
