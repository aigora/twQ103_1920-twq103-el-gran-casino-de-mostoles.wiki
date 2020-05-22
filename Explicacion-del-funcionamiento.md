Ahora se explicaran diferentes funcionalidades del trabajo, como generar números aleatorios o el sistema de registro y login.
Para generar un numero aleatorio tan solo se necesita un codigo determinado:
`srand(time(NULL));`Significa que use la hora del dispositivo para generar un numero aleatorio. Como nunca es la misma hora exactamente se generan numeros diferentes.
`	for(w=0;w<5;w++){
					maquina.v1[w]=(rand()%199)+1;
					maquina.v2[w]=(rand()%199)+1;
					maquina.v3[w]=(rand()%199)+1;
					maquina.v4[w]=(rand()%199)+1;
					maquina.v5[w]=(rand()%199)+1;
				}`En este caso el rand genera un numero aleatorio del 1 al 200.

El sistema de registro y login es algo mas complejo, ya que usa ficheros.
Si eliges registro:
![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(13).png)
Despues de introducir un nickname y una contraseña adecuada, buscara en el fichero si hay un nickname igual. Si noy hay ninguno se imprimira el vector de estructuras con todos los datos del fichero al principio mas el nuevo introducido.
Si eliges login:
![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(14).png)
El programa simplemente te pedira un nickname y una constraseña y si coinciden con alguna guardada en el fichero te dejara continuar con el programa.

El BlackJack funciona de forma que a la hora de obtener tus dos primeras cartas tu solo veas una del crupier, tal y como pasa en los casinos de verdad. 
La posibilidad de que el as cambie de valor de 1 a 11 funciona con simples if
![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(15).png)
Las tragaperras pueden parecer mas complejas pero es todo lo contrario. Simplemente se generan 25 numeros(jugando solo con los 15 primeros para parecerse a las reales) y segun su valor se crean otras variables con letras,ademas de aumentar un contador para la hora de comprobar las ganancias.
![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(16).png)
A la hora de comprobar las ganancias hemos creado tres bucles dependiendo de la cantidad de lineas con las que juegues, en los cuales solo comprueba el contador creado anteriormente y te aumenta el dinero segun tu suerte.
![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(17).png)

Lo ultimo a explicar del trabajo es el proceso de actualizacion del dinero.
Si has escogido registrarse se volvera a imprimir el vector de estructuras guardado con el dinero actualizado y aumentando en uno el tamaño del fichero. Si has escogido login se acutualizara tu dinero y no se añadira nada al fichero.
![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(18).png)