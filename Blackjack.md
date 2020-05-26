## Funcionamiento de la librería blackajack.h
Todas las funciones que emplea el juego blackjack se encuentran en la librería [blackjack.h](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/blackjack.h). Estas son las siguientes:
* `char *crearbaraja(int n);` Es una función que crea un número de barajas. Este viene determinado por el entero introducido y devuelve un puntero que apunta a una cadena de caracteres que contiene las barajas. Los "0" serán interpretados como "10".  
* `char *barajar(char *baraja);` Esta función recibe un puntero que apunta a la cadena de caracteres que contiene la baraja y devuelve otro puntero pero esta vez con las cartas en un orden aleatorio, es decir barajadas. Para ello utiliza la función `aleato` ,descrita en la página de inicio.  
* `float juego(char *baraja,float apuesta, float saldo);` En esta función se encuentra la mayoría de líneas de código del blackjack. En ella se introduce la baraja barajada, la apuesta del jugador y su saldo y tras llevar a cabo una ronda del juego devuelve  el nuevo saldo del jugador. Dentro de esta función se llama varias veces a la función `cambio` y al a función `resultado`.  
* `int cambio(char cartas[]);` Esta función es utilizada dentro de `juego` para darle un valor numérico a cada carta. Se introduce una cadena de caracteres que corresponden a las cartas del jugador o del crupier y se devuelve el valor combinado de esas cartas teniendo en cuenta que si hay un "A" puede valer 1 o 11 dependiendo de lo que convenga al jugador.  
*`float resultado(int jugador, int crupier, float saldo, float apuesta);` A esta función se le introducen los valores de las cartas del jugador, las cartas del crupier, el saldo del jugador y su apuesta y tras evaluar quien gana y quien pierde devuelve el saldo final del jugador.  
## ¿Cómo funciona el Blackjack?  
El funcionamiento del blackjack sigue la siguiente estructura:  
### 1. Comienzo
Primero se ejecuta la función crear baraja y se imprime en pantalla para comprobar que no hay trampas y se imprime el saldo del jugador o jugadores. A continuación se le da la opción al jugador o jugadores de leer una breve explicación de las reglas. ![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/blackjack/1.JPG)  
### 2. Juego  
Jugará un jugador contra el crupier y tras elegir la apuesta tendrá las opciones de pedir carta, doblar su apuesta o finalizar la ronda. ![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/blackjack/2.JPG)  
* Pedir carta: ![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/blackjack/p.JPG)
En este caso al superar la puntuación de 21 el jugador pierde y se acaba la ronda. Siempre que no se superen los 21 puntos el jugador podrá pedir las cartas que desee.  
* Doblar apuesta: ![]() 

