# Bienvenido al gran casino ETSIDI  
![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/logo.png)
## ¿Cual es el objetivo del trabajo?  
Nuestro principal objetivo era realizar varios juegos recreativos que podrías encontrar en un **casino**, con un sistema de apuestas y un saldo que se fuese rebajando.  
Todos los juegos utilizan de una manera u otra la aleatoriedad para conseguir números, por lo que es normal encontrarse en las librerías e incluso en el propio código del trabajo funciones aleatorio que poseen la siguiente estructura.  
```
int aleato(int minimo,int maximo)
	{ 	int numero;
		numero=rand()%((maximo-minimo)+1)+minimo;
		return numero;
	}
```  
Esta función hace uso de las librerías `time.h`y `stdlib.h`. Su función es obtener un numero entre los intervalos fijados.  
