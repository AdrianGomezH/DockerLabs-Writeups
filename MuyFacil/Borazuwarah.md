Encendemos la máquina

<img src="./media/Borazuwarah_img/image.png" style="width:6.26042in;height:3.45833in" />

Escaneamos puertos y versiones

<img src="./media/Borazuwarah_img/image2.png" style="width:6.26042in;height:1.9375in" />

Analizamos la página web del puerto 80

<img src="./media/Borazuwarah_img/image3.png"
style="width:6.26042in;height:2.77083in" />

Solo hay una imagen de un huevo kínder, vamos a ver que hay dentro de la
imagen, con la herramienta **steghide** encontramos un archivo oculto
“secreto.txt” que nos dice que hay que seguir buscando en la imagen,
buscaremos ahora en sus metadatos.

<img src="./media/Borazuwarah_img/image4.png"
style="width:6.26042in;height:1.78125in" />

Con el comando **exiftool** sacamos los metadatos de la imagen del huevo
kínder y encontramos en la descripción un usuario

<img src="./media/Borazuwarah_img/image5.png"
style="width:6.26042in;height:2.94792in" />

Ahora que ya tenemos un usuario y el puerto ssh abierto podemos probar a
entrar con fuerza bruta usando **hydra**

Ahora que ya tenemos la contraseña del usuario “borazuwarah” vamos a
conectarnos al ssh.

<img src="./media/Borazuwarah_img/image7.png"
style="width:6.26042in;height:1.71875in" />

Vemos que el usuario borazuwarah puede ejecutar el comando “/bin/bash”
con privilegios de super usuario sin necesidad de aportar contraseña asi
que sera tan simple como ejecutar ese comando y ya tendremos una consola
root.

<img src="./media/Borazuwarah_img/image8.png"
style="width:5.91749in;height:1.52105in" />

Y ya tendríamos la máquina comprometida.
