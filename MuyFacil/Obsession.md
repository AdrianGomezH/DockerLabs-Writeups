Encendemos la máquina.

<img src="./media/Obsession_img/image.png" style="width:5.77083in;height:4.40734in" />

Escaneamos puertos y versiones.

<img src="./media/Obsession_img/image2.png"
style="width:6.26042in;height:2.39583in" />

Como siempre veamos primero la página web y si no sacamos nada iremos a
probar el usuario anónimo para el ftp.

<img src="./media/Obsession_img/image3.png" style="width:6.26042in;height:2.875in" /><img src="./media/Obsession_img/image4.png"
style="width:3.49007in;height:1.16683in" />

Al final de la página vemos un correo electrónico que podría ser un
usuario, de momento lo dejaremos ahí y vayamos a ver el ftp.

<img src="./media/Obsession_img/image5.png"
style="width:6.26042in;height:3.28125in" />

Efectivamente hemos podido entrar como anonymous y hemos encontrado un
par de archivos de texto que ahora veremos qué contienen.

<img src="./media/Obsession_img/image6.png"
style="width:6.26042in;height:3.15625in" />

El primero parece un chat de un tal Gonza y Russoski, asumimos que quizá
son 2 usuarios posibles para SSH, hablando de su entrenamiento y de una
muchacha, y el segundo parece una lista de cosas que le quedan por hacer
donde vemos que tiene algunas configuraciones que no debería. Vamos a
buscar la contraseña de russoski con hydra.

Perfecto, ahora que ya tenemos la contraseña pasemos a entrar al SSH a
ver qué esconde.

<img src="./media/Obsession_img/image8.png"
style="width:6.26042in;height:3.30208in" />

Mira por dónde, esta es la configuración que se le había olvidado
cambiar a russoski, podemos usar vim como root, pues ahora con ayuda de
[GTFOBins](https://gtfobins.linuxsec.org/) vamos a escalar los
privilegios.

<img src="./media/Obsession_img/image9.png"
style="width:6.26042in;height:1.27083in" /><img src="./media/Obsession_img/imagea.png"
style="width:6.13627in;height:1.77108in" />

Y ya tenemos permisos de root y la máquina comprometida.

<img src="./media/Obsession_img/imageb.png"
style="width:5.35491in;height:2.35449in" />

PD: En la carpeta /root encontramos la URL al video que russoski le ha
hecho a la tal Nagore. Aqui lo teneis para los curiosos.

<https://www.youtube.com/shorts/_v8GzGReTAk>
