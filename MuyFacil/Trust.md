Primero de todo iniciamos la máquina vulnerable con el comando bash y
los archivos auto_deploy y trust que vienen en el .zip

<img src="./media/Trust_img/image.png" style="width:5.35491in;height:4.21934in" />

Hacemos un escaneo de los puertos con nmap y lo guardamos en el archivo
“Puertos”.

**nmap 172.18.0.2 -sS --open -min-rate 5000 -oG Puertos**

Lista de argumentos del comando:

- Ip

- Tipo de escaneo, Stealth (S), Versión (V), etc.

- --open, para que solo nos muestre puertos abiertos

- -min-rate 5000, para elegir la velocidad minima del escaneo haciendo
  que este vaya más rápido

- -oG para dirigir el output del escaneo a un archivo “Puertos” y asi
  poder leerlo en cualquier momento sin necesidad de escanear otra vez

<img src="./media/Trust_img/image2.png"
style="width:6.26042in;height:1.39583in" />

Vemos que están los puertos 22 para servicio SSH y 80 para servicio
HTTP, ahora haremos un nuevo escaneo para ver la versión en la que
corren estos servicios.

Utilizaremos el mismo comando nmap de antes, pero cambiando el argumento
de escaneo de Stealth (S) a Versión (V) y que lo ponga en un archivo
“Servicios” para poder leerlo en cualquier momento.

**nmap 172.18.0.2 -sV --open -min-rate 5000 -oG Versiones**

<img src="./media/Trust_img/image3.png"
style="width:6.26042in;height:1.58333in" />

De momento dejaremos las versiones de lado ya que no hará falta explotar
las versiones de momento.

Vale una vez obtenida toda la información con nmap procedemos a buscar
información dentro de los puertos abiertos, empezaremos por el 80
buscando en el navegador la ip de la máquina para ver que página web
está hosteando.

<img src="./media/Trust_img/image4.png"
style="width:6.26042in;height:2.88542in" />

Vemos que está hosteando la página por defecto de Apache2, vamos a ver
su código fuente (Ctrl + U) a ver si podemos sacar algo.

En el código fuente no parece haber nada relevante así que podemos pasar
a la siguiente herramienta para conseguir información de una página web.
Usaremos la herramienta GoBuster para buscar carpetas o archivos ocultos
dentro de la página y usaremos el comando de la siguiente manera.

**gobuster dir -u http://172.18.0.2 -w
/usr/share/wordlists/dirbuster/directory-list-lowercase-2.3-medium.txt
-x php,pdf,html**

Explicación del comando:

- “dir” sirve para poner el comando gobuster en modo enumeración de
  directorios.

<!-- -->

- “-u <http://172.18.0.2>” el argumento –u sirve para dar la url de la
  página objetivo.

- “-w
  /usr/share/wordlists/dirbuster/directory-list-lowercare-2.3-medium.txt”
  el argumento –w sirve para darle una lista de palabras clave que
  podrian ser directorios o archivos ocultos.

- “-x php,pdf,html” el argumento –x sirve para buscar específicamente
  archivos con esas extensiones.

<img src="./media/Trust_img/image5.png"
style="width:6.26042in;height:3.70833in" />

Perfecto, hemos encontrado un archivo oculto llamado “secret.php” ahora
tendremos que dirigirnos al navegador y buscar ese archivo poniendolo
directamente en la url.

http://172.18.0.2/secret.php

<img src="./media/Trust_img/image6.png"
style="width:6.26042in;height:3.05208in" />

Vale, nos encontramos con un mensaje que dice que esta web no se puede
hackear, veamos si es verdad, de primeras nos da un nombre, Mario, luego
de comprobar el código fuente vemos que no hay más información oculta en
la página así que ahora que tenemos un posible usuario podemos ir al
puerto 22 a ver si este usuario “mario” existe y si podemos crackear la
contraseña con enumeración usando la herramienta “hydra”. Una aclaración
importante es que los usuarios que tengan nombres propios empezarán por
mayúscula en las pistas porque son nombres, obvio, pero a la hora de
enumerar, los usuarios irán con minúscula así que si haces el hydra con
“Mario” y no te sale ya sabes porque es.

**hydra -l mario -P /usr/share/wordlists/rockyou.txt ssh://172.18.0.2**

Explicación del comando:

- “-l mario” el argumento **–l** requiere un usuario, también existe en
  argumento **–L** que requiere una lista de usuarios.

- “-P lista” el argumento **–P** requiere una lista de contraseñas,
  también existe **–p** que requiere solo una contraseña.

- “servicio://ip” en el último argumento se indica qué servicio y a que
  ip va hydra a intentar conectarse, en este caso al servicio **ssh** de
  la ip **172.18.0.2**

- Consejo, por defecto hydra trabaja con “–t 4”, significa que hará 4
  tareas paralelamente, si quieres que funcione más rápido puedes
  añadirle el argumento “-t 16” para que vaya más rápido, ten en cuenta
  que esto funciona porque es una máquina vulnerable hecha para ser
  explotada, en el mundo real cuanto más rápido más fácil de detectar
  eres y recuerda que queremos ser lo más sigilosos posible. (También
  aplica al –min-rate del comando nmap)

Genial, hemos encontrado la contraseña del usuario “mario”, la tapo para
que lo hagas tú, ahora toca conectarse al servicio ssh y ver qué acceso
tiene este usuario mario en la máquina. Para acceder a un servicio solo
necesitas poner el servicio y como argumentos el usuario y la ip
separadas de un @.

**ssh mario@172.18.0.2**

<img src="./media/Trust_img/image8.png"
style="width:6.26042in;height:2.44792in" />

Y ya estamos dentro como mario, pero esto aún no ha acabado, necesitamos
privilegios de root así que ahora nos toca buscar información dentro de
los archivos, buscar que permisos tiene mario, etc. Hasta encontrar una
manera de convertirnos en root.

Lo primero que haremos será dar una vuelta por los archivos cercanos,
haremos **pwd** para ver en que carpeta estamos y solo miraremos las
carpetas que tenemos cerca, de momento no hace falta irse muy lejos a
buscar.

<img src="./media/Trust_img/image9.png"
style="width:4.53188in;height:1.77108in" />

Podemos ver que nos encontramos en la carpeta /home/mario, también vemos
que la carpeta está vacía y también vemos que mario es el único usuario
dentro de la carpeta /home. A la vista de que no podemos sacar ningún
otro usuario tocará ver que privilegios tiene mario y cómo podemos
explotarlos para convertirnos en root.

Con el comando **“sudo -l”** listamos los comandos que mario puede
ejecutar con privilegios de super usuario.

<img src="./media/Trust_img/imagea.png" style="width:6.26042in;height:1.625in" />

Nos encontramos que mario puede ejecutar **“vim”** como super usuario,
ahora solo falta buscar como vim puede darnos privilegios de root. Para
ello utilizaremos una página que se llama
[GTFOBins](https://gtfobins.linuxsec.org/).

<img src="./media/Trust_img/imageb.png" style="width:6.26042in;height:5.5625in" />

Aquí filtraremos por la función “shell” y abajo en el buscador pondremos
“vim”.

<img src="./media/Trust_img/imagec.png"
style="width:6.26042in;height:2.78125in" />

Ahora entraremos en vim y veremos que comando tenemos que poner dentro
de vim para que nos abra una shell.

<img src="./media/Trust_img/imaged.png"
style="width:6.26042in;height:2.03125in" />

Aquí tenemos el comando que nos dará los privilegios. Vim es un editor
de texto que permite escribir comandos del sistema operativo
directamente desde su interfaz mediante el comando interno “:!” y esto
es un grave error de seguridad.

El comando **“sudo vim –c** **‘:!/bin/sh’”** funciona de esta manera:

sudo vim - abre vim con permisos de root

-c ‘:!/bin/sh’ - ejecuta el comando interno :! que lanza /bin/sh como
root.

<img src="./media/Trust_img/imagee.png"
style="width:6.21962in;height:1.95861in" />

Y con esto ya tendríamos privilegios de root y habríamos terminado la
máquina.
