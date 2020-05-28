# ¿Cómo funciona la Ruleta?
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

El funcionamiento de este juego es muy simple y se asemeja mucho al de una ruleta europea real.

### 1. Inicio
Se da al usuario la opción de ver las reglas o empezar a jugar directamente.
Una vez se ha superado este bucle se elige el dinero que se quiera apostar (para este juego no hay apuesta mínima).

![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/ruleta/menu%20inicial.png?raw=true)

### 2. El juego
Una vez pasado el menú de selección, el jugador selecciona la apuesta que desee de entre las 8 opciones existentes.
Después, dentro de la apuesta elegida debe de, a su vez, seleccionar una de las nuevas opciones disponibles, la cual conformará la apuesta definitiva del jugador y la misma depende también de la propia característica a la que se esté apostando.

![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/ruleta/apuestas.png?raw=true)

### 3. Premio

Si ha habido suerte, el jugador recibirá el dinero que le corresponda acorde a lo apostado.

![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/ruleta/ganar.png?raw=true)


### 4. Final del juego

Para terminar, se da la opción de jugar de nuevo, cambiar a otro de los juegos disponibles en el casino o abandonar la partida. 

![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/ruleta/cambio%20de%20juego.png?raw=true)





