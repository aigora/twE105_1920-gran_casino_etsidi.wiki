## Funciones de la librería ruleta.h
Como el resto de juegos, todas las funciones de la ruleta se encuentran en la librería ruleta.h. Las funciones y sus prototipos son los siguientes:
* `int aleator(int minimo,int maximo)`Esta función genera un número aleatorio del 1 al 36 el cual será empleado en todas las funciones posteriores.
* `int comprobarPar(int numero)` Se verifica si el número generado por la función anterior es par o impar.
* `int comprobarColor(int numero)`En este caso la función se encargará de comprobar si nuestro número aleatorio es rojo o negro.
* `int comprobarMitad(int numero)`Gracias a esta función averiguaremos a cual de las 2 mitades pertenece nuestro número.
* `int comprobarColumna(int numero)`Esta función nos ayudará a saber si el valor generado aleatoriamente está en la columna que nos interesa o no. 
* `int comprobarDocena(int numero)`Igual que en el caso anterior pero esta vez con las docenas.
* `int comprobarFila(int numero)`Aquí la funcion comprueba las filas.
* `int compruebaCalle(int numero)`Esta función tiene el propósito de comprobar en cual de las 12 calles se encuentra nuestro número.

## Mecanismo de funcionamiento de la ruleta



