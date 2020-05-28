## Funciones de la librería bingo.h
Como el resto de juegos, todas las funciones del bingo se encuentran en la librería [bingo.h](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/bingo.h). Las funciones y sus prototipos son los siguientes

* `int aleat(int minimo,int maximo)` Es una función que genera números aleatorios, está explicada en la página de inicio  
* `void reglas(int n);` Esta función lo único que hace es imprimir las reglas del bingo, el `int`que recibe no es más que el número de jugadores  
* `void disenocarton(int matriz[][5],int n, int c);` La función diseñar cartón recibe una matriz con su numero de filas y columnas y utiliza un `scanf` para ir rellenando la matriz. No hace falta utilizar punteros por ser una matriz. La propia función llama a la función `comprobarcarton` y a `ordenarcarton` en el caso de que hubiese algún error en el cartón ya que el cartón del bingo solo puede tener 3 filas y cinco columnas, y no puede haber más de tres número de una misma decena; saldría un mensaje para que se volviese a introducir el cartón hasta que este esté realizado perfectamente. 
* `void ordenarcarton(int matriz[][5],int n, int c);` esta función es completamente estética ya que su única función es ordenar los elementos de manera creciente en las columnas de tal manera que el resultado final se asemeje lo máximo posible a un cartón de bingo real.
* `int comprobarcarton(int matriz[][5], int n,int c);`Esta función recorre la martriz contando el número de elementos que hay de cada decena, en caso de que haya mas de 3 elementos por decena devolvería un **1**, un **2** si no hay errores.  
* `void cartonaleatorio(int matriz[][5],int n, int c);` Genera un cartón aleatorio utilizando primero la función `int aleat(int minimo,int maximo)`. Posteriormente se va comprobando el número de elementos por decena y, en el caso de que haya mas de tres elementos por decena, se suma o resta un pequeño número para que vaya cambiando de decena y se vaya ajustando poco a poco. En el caso de que los números que se repiten sean de la última decena se hace un procedimiento especial para que no de número mayores de 99. Además luego se recorre la matriz para comprobar que no hay ningún tipo de repetición. Sin embargo, debido al uso de bastantes números aleatorios, se ha comprobado que tras muchas ejecuciones del juego continuadas puede darse el caso de que la generación del cartón aleatorio falle, por lo que se ha instaurado en el programa final una pregunta al usuario para que compruebe si su cartón esta bien diseñado y que tampoco coincida con el cartón de otro jugador.  
* `void display(int matriz[][5],int n, int c);` Esta función utiliza barras bajas `_` y barras `|` para simular un rectángulo donde dentro se encuentran los datos numéricos del cartón.  
* `int bingolinea(int matriz[][5],int n, int c,int numero);` La función toma el cartón y sus dimensiones y un numero `int` que representaría en un bingo real la bola que sale de la urna. En resumen la función recorre el cartón en búsqueda de ese número y lo sustituye por un **0** a modo de ficha que se sitúa encima. Además comprueba si hay lineas, bingo o nada, devolviendo un valor diferente para cada caso.
* `void saldobingo(float *saldo,float mas);` Esta función tiene una complejidad mínima, su único objetivo es modificar el saldo incrementándolo con el `int mas`, solamente para no ocupar más en el código final y utilizar al máximo las funciones.  
  
  
## ¿Cómo funciona el Bingo?  
El funcionamiento del bingo es sencillo y se asemeja bastante a lo que ocurriría en un bingo real, solo que mucho más automatizado y directo  
### 1. Comienzo  
Primero se ejecuta la función reglas:  ![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/bingo/reglas.PNG)   
**Tal como indica, se recomienda jugar con más de un jugador**
Una vez se ejecutan las reglas se inicia un bucle que va a ir pidiendo a los usuarios si quieren diseñar su cartón, generarlo aleatoriamente o sacarlo del fichero;descontando en cada caso su correspondiente cantidad de dinero, y si no tuviese el dinero suficiente saldría un aviso para que se ingresase más dinero.  
  * Diseñado: ![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/bingo/diseno.PNG)
  * Aleatorio: ![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/bingo/aleatorio.PNG)    
  * Sacado de fichero: ![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/bingo/fichero.PNG) Para que los cartones sacados del fichero no coincidan se instaura un bucle for para que coja el cartón de su posición y en el caso de que se llegue al `EOF`se vuelve a comenzar  
  
Una vez sacado el cartón se da la opción de guardarlo en el fichero `cartones.txt`, manteniéndolo para siguientes jugadas

### 2.Desarrollo de la acción  
Una vez se hayan diseñado o seleccionado los cartones se comienza automáticamente a sacar números aleatorios entre el 1 y el 99. Esto se realiza mediante un vector que se rellena con los números del 1 al 99. A continuación se ejecuta la sentencia `bolita=aleato(1,99);` y a continuación se sustituye el valor del vector donde se encuentra el valor generado por aleato por un 0. Es decir, siempre y cuando el valor del vector no sea un 0 se imprimirá el resultado de bolita, consiguiendo así que se consigan sacar todos los números del 1 al 99.  

Automáticamente se ejecuta la función de comprobar si se tiene o no en el cartón y se muestre el cartón. Además se ha utilizado un `switch case` en función de los valores que devuelva `int bingolinea(int matriz[][5],int n, int c,int numero);` ya que indica si se ha conseguido linea, bingo o nada. En el caso de que se haya encontrado bino se guarda la posición en `ganador`; es por esto la razón de que la condición del bucle while sea que que `ganador==-1 ` ya que no hay posición -1 en un vector  
Para continuar y sacar una nueva bola se debe pulsar una tecla cualquiera y enter   
![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/bingo/Sacado%20de%20bolas%20.PNG)  
Si se encuentra una linea se imprime este mensaje y se incrementa el contador del número de lineas de 0, que será esencial para la posterior asignación de los premios  
![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/bingo/linea.PNG)  
   
### 3.Final  
Si se obtiene bingo, es decir que todos los elementos del cartón ya han salido, obtiene bingo y por lo tanto gana la partida el primero que consiga esto, es decir no va a haber dos ganadores, solo un por partida, el resto ganará el dinero de lineas. En el caso de que haya un empate, el bingo lo ganará el primer jugador de la lista que tenga bingo.
Además terminará el juego y se imprimirán las ganancias de cada uno ya sumadas a su saldo:  
![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/bingo/final.PNG)  
  
  
**las imágenes no corresponden a la misma jugada, por eso la incrementación de los saldos no coincide con los premios(12 por cada linea y 80 por el bingo total**  
  






