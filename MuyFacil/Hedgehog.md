Encendemos la máquina

<img src="./media/Hedgehog_img/image.png" style="width:6.26042in;height:3.72917in" />

Escaneamos puertos y versiones.

<img src="./media/Hedgehog_img/image2.png" style="width:6.26042in;height:2.625in" />

Vamos a darnos un paseo por la página web.

<img src="./media/Hedgehog_img/image3.png" style="width:5.2924in;height:1.67732in" />

Solo tenemos la palabra “tails”, probamos a usarla como usuario en hydra
para entrar por SSH, pero vemos que tarda demasiado así que lo más
probable es que la contraseña **no está en las primeras líneas del
archivo rockyou** eso nos hace pensar que tails no es tan solo un
usuario, sino que una pista para darle la vuelta al archivo rockyou y
ver las ultimas líneas primero. Invertimos el rockyou utilizando el
comando

**tac rockyou.txt \> rockyou_invertido.txt**

<img src="./media/Hedgehog_img/image4.png"
style="width:6.26042in;height:1.10417in" />

Probamos ahora con hydra.

<img src="./media/Hedgehog_img/image6.png"
style="width:6.26042in;height:3.60417in" />

Una vez dentro vemos que puede hacer el usuario tails con **sudo –l**

<img src="./media/Hedgehog_img/image7.png"
style="width:6.26042in;height:0.83333in" />

Vemos que podemos pasar al usuario sonic.

<img src="./media/Hedgehog_img/image8.png"
style="width:6.26042in;height:1.97917in" />

Una vez en el usuario sonic probamos sudo –l de nuevo y vemos que
podemos ejecutar comandos como root con sudo así que ya solo falta
generar una bash.

<img src="./media/Hedgehog_img/image9.png"
style="width:6.26042in;height:1.90625in" />

Y ya estaría comprometida la máquina.
