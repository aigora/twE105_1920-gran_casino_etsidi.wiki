## Funciones de la ruleta
***

Como el resto de juegos, todas las funciones de la ruleta se encuentran en la librería `ruleta.h`. Las funciones y sus prototipos son los siguientes:

* `int aleator(int minimo,int maximo);`Función que generará el número aleatorio en a la apuesta que nos interese.
* `int comprobarPar(int numero);`Se encarga de comprobar si el numero aleatorio es par o impar.
* `int comprobarColor(int numero)`Función la cual  
* `int comprobarMitad(int numero)`En este caso tan solo se comprobará si el número introducido es par o impar.
* `int comprobarColumna(int numero)`Ahora se va a verificar si el número está en la columna que nos interesa o no.
* `int comprobarDocena(int numero)`Aquí la función comprueba en cual de las 3 docenas se encuentra el número aleatorio.
* `int comprobarFila(int numero)`La función compara el número aleatorio con cada una de las filas.
* `int compruebaCalle(int numero)`Igual que en los casos anteriores pero en este caso con las calles.

## ¿Cómo funciona la ruleta?

El mecanismo de juego es muy sencillo, ya que tan solo tienes que elegir una de las 8 apuestas disponibles
