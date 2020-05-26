## Funciones en la máquina tragaperras  
Como el resto de juegos, todas las funciones de la máquina tragaperras se encuentran en la librería `Maquina_tragaperras.h`. Las funciones y sus prototipos son los siguientes:
* `int aleat(int minimo, int maximo)`: es una función que genera números aleatorios (está explicada en la página de inicio).
* `void vueltas(int rodillos[3][3], int filas, int columnas)`: el principal objetivo de esta función es crear una matriz de tres filas y tres columnas, donde cada columna de esta matriz representa un rodillo de la máquina tragaperras.  
La disposición de los números de esta matriz vendrá dada por la función de aleatoriedad. Estos números serán lo equivalente a los símbolos de una máquina tragaperras. Sin embargo, los números que pueden salir en esta matriz están comprendidos entre el 0 y el 7, ya que cuanto mayor sea la cantidad de números, más combinaciones posibles y por tanto las posibilidades de que se gane se disminuyen. 
* ` float ganado(int rodillos[3][3], int filas, int columnas)`: esta función calcula las ganancias obtenidas por el jugador dependiendo de los números que le hayan salido. 

## ¿Cómo funciona la máquina tragaperras?  
El juego se dispone de la siguiente manera: 
### 1. Comienzo  
Lo primero que te preguntará el juego es si sabes jugar, en caso afirmativo podrás comenzar, pero en caso de que no se sepa, se dará la opción de leer las reglas del juego. ![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/maquinaslots/Comienzo.PNG?raw=true)
Una vez se hayan leído las reglas, se le pedirá al jugador que haga su apuesta. Esta tendrá que estar comprendida entre lo que dicta el juego (5-10) y tendrá que ser menor al saldo de dicho jugador. Si no es así saldrá una aviso indicando al jugador la necesidad de ingresar más dinero si se quiere jugar.

### 2. Desarrollo de la acción  
El programa comenzará a generar números aleatorios comprendidos entre 0-7, estos números compondrán los rodillos (columnas de la matriz) de la máquina.![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/maquinaslots/proceso.PNG?raw=true)

### 3. Final  
Se calcularán las ganancias del jugador dependiendo de los números que se hayan obtenido. Estas se imprimirán en pantalla y serán automáticamente sumadas al saldo del jugador. ![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/maquinaslots/victoria.PNG?raw=true)

