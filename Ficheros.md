# Los Ficheros del Casino  
  
  
## jugadores.txt  
La funcion de este [fichero](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Ficheros/jugadores.txt) es básicamente guardar la información de la estructura usuario que se encuentra en el código:  
```
typedef struct{
		char nombre[30];
		char apellido[30];
		char contrasena[15]; 
		int saldo; //int, long int
		  int carton[3][5];
}usuario;
```  
Los datos se encuentran distribuidos de la siguiente manera: ` saldo\t nombre\t apellido\t contraseña\n ` 
La razón por la que utilicemos el tabulador como método de separación fue que nos daba errores en la lectura de los nombres y apellidos si utilizábamos otras separaciones como comas puntos o puntos y comas.  
Hay que diferenciar dos accesos al fichero:
1. Al principio del código se abre el fichero leyéndolo para buscar un usuario si ya ha jugado antes o se abre en modo añadir para registra un nuevo usuario  

2. Al final del código, se guardan todos los datos del fichero en un nuevo vector de estructuras y se modifica el saldo en el caso de que se haya modificado, guardando otra vez los datos en el fichero, ahora en modo escritura.  
  
## cartones.txt  
Este [fichero](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Ficheros/cartones.txt) se utiliza únicamente en el juego del bingo.  
Su función es almacenar cartones ya que el usuario puede elegir entre diseñar su cartón, generarlo aleatoriamente o **sacarlo del fichero**.  
Los datos se almacenan en la matriz cartón de la estructura usuario y los datos están almacenados separados por comas y por filas.
Es decir, el cartón:  
```
1 20 40 56 76  
3 22 43 58 78  
6 29 45 59 79  
```
se va a guardar como` 1,20,40,56,76,3,22,43,58,78,6,29,45,59,79 ` 
Así pues, cuando el usuario genera un cartón aleatoriamente o lo diseña, siempre le aparecerá la opción de guardarlo en el fichero ( se abre el fichero en modo añadir) y tenerlo disponible para próximas jugadas.
