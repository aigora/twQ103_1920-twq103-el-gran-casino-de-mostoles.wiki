


# **EL GRAN CASINO DE MOSTOLES**

# Contenido del trabajo:
El trabajo es un simulador de un casino que contiene los juegos de BlackJack y una modalidad de maquina tragaperras o tragamonedas. El programa cuenta  con un sistema de registro y login con el cual se va actualizando tu dinero según vas jugando y se guarda para la próxima vez que entres. También tienes la opción de ingresar más dinero al comenzar la partida y de sacar dinero cuando acabes.
## Funciones del trabajo:
El programa cuenta con varias funciones.
La primera genera un numero aleatorio del 1 al 13 para jugar al BlackJack, recibiendo ya los dos primeros elementos. Como todas las figuras valen 10, su valor se iguala a 10. La siguiente parte del código es para poder usar el as como 1 y como 11, dependiendo de tus demás cartas. La función te devuelve el total de las cartas.


![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(1).png)


La segunda funcion muestra simplemente la tabla de premios de las tragaperras.

![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-demostoles/blob/images/Captura%20de%20pantalla%20(2).png)

Las utimas dos funciones imprimen por pantalla el menu de informacion que te explica ambos juegos.


![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(5).png)


# **Modo de uso**
Al empezar el programa, se pide que se introduzca 1 o 2, bien para registrarse (1), o para iniciar sesión (2). 
Si introduces 1, tendrás que meter un numero de usuario y una contraseña. Si la contraseña es menor 6 o mayor que 14, se dice imprime por pantalla “Contraseña incorrecta” y se vuelve a pedir hasta que se introduzca una contraseña valida. Si el nombre de usuario introducido esta ya registrado, se pide que se vuelva a introducir hasta que se introduzca uno que no este ya registrado. Cuando te registras automáticamente empiezas con 500 euros de saldo.
Si introduces 2, introduces tu nombre de usuario y tu contraseña que ya has registrado. Si introduces una contraseña incorrecta o un nombre de usuario incorrecto, se vuelve a pedir hasta que se introduzca de forma correcta. Al iniciar sesión, empiezas con el dinero con el que terminaste la ultima vez que jugaste.


![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(6).png)


Una vez que el programa tiene un usuario con el que empezar a jugar, se ofrece la posibilidad de ingresar la cantidad de dinero que el jugador desee. Si se quiere ingresar dinero, se introduce 1, sino se introduce cualquier otro número y el programa continúa. Si se introduce 1, el programa pide por pantalla la cantidad que desea introducir el usuario, y esa cantidad se suma a la cantidad de dinero que ya tenia el usuario.
Una vez que se ha llevado a cabo esta acción, se pregunta al usuario si quiere jugar al blackjack o a las tragaperras. Si el usuario introduce un 1, se iniciará el blackjack y si introduce un dos las tragaperras.


![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(7).png)


En el blackjack, el programa preguntara si se desea una carta nueva, si no lo deseas o si deseas doblarte. El resto lo hace el propio programa. Si decides que quieres una carta, el programa te generará otra carta. Si decides que no quieres mas cartas, el programa calcula las cartas del crupier y se ve quien ha ganado el juego


![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(8).png)


En las tragaperras, el programa pregunta al usuario con cuantas líneas quieres jugar si con una, dos o tres. Después se ejecuta y se ve si has ganado o has perdido.


![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(10).png)


Después de cada juego, se pregunta al usuario si desea volver a jugar o no. Si desea volver a hacerlo, se vuelve a preguntar si desea jugar a las tragaperras o al blackjack. 


![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(11).png)



Si por el contrario no desea volver a jugar, el programa te da la opción de retirar el dinero que tienes. Si lo quieres retirar, el programa te pide la cantidad a retirar y se termina. Si el usuario no quiere retirar nada de dinero, el programa se finaliza.


![](https://github.com/aigora/twQ103_1920-twq103-el-gran-casino-de-mostoles/blob/images/Captura%20de%20pantalla%20(12).png)

