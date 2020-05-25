## ¿Cómo funciona el bingo?
Como el resto de juegos, todas las funciones del bingo se encuentran en la librerí* a [bingo.h](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/bingo.h). Las funciones y sus prototipos son los siguientes

* `int aleat(int minimo,int maximo)` Es una función que genera números aleatorios, está explicada en la página de inicio  
* `void reglas(int n);` Esta función lo único que hace es imprimir las reglas del bingo, el `int`que recibe no es más que el número de jugadores  
* `void disenocarton(int matriz[][5],int n, int c);` La función diseñar cartón recibe una matriz con su numero de filas y columnas y utiliza un `scanf` para ir rellenando la matriz. No hace falta utilizar punteros por ser una matriz. La propia función llama a la función `comprobarcarton` y a `ordenarcarton` en el caso de que hubiese algún error en el cartón ya que el cartón del bingo solo puede tener 3 filas y cinco columnas, y no puede haber más de tres número de una misma decena; saldría un mensaje para que se volviese a introducir el cartón hasta que este esté realizado perfectamente. 
* `void ordenarcarton(int matriz[][5],int n, int c); esta función es completamente estética ya que su única función es ordenar los elementos de manera creciente en las columnas de tal manera que el resultado final se asemeje lo máximo posible a un cartón de bingo real  
* 