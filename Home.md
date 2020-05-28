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
Esta función hace uso de las librerías `time.h` y `stdlib.h`. Su función es obtener un numero entre los intervalos fijados.
## ¿Cómo nos hemos repartido el trabajo?  
Uno de las características del trabajo en la que todos coincidimos fue en que tuviese una buena repartición de la carga de trabajo. Para ello decidimos estructurar el casino en 4 juegos diferentes, sin saber en un principio cuales iban a ser con seguridad. Tras una pequeña investigación de los juegos que puede haber en un casino llegamos a los siguientes:  
* La ruleta-@alvallcue  
* Blackjack-@Ssanchez2002  
* Máquina tragaperras-@msanzp  
* El bingo-@idopazo  
  
En cuanto a lo que supone el entorno del código, como puede ser el registro de usuarios, el menú de inicio o el guardado de los datos modificados en un nuevo fichero se realizó conjuntamente mediante videollamadas. Estas reuniones las realizábamos mediante la aplicación [Discord](https://discord.com/)
  
  
## Funcionamiento de la estructura global del Casino  
![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Diagrama%20de%20flujo.png)
Los datos de los usuarios están recogidos en un vector de estructuras, siendo la estructura:  
```
typedef struct{
		char nombre[30];
		char apellido[30];
		char contrasena[15];
		float saldo; //int, long int
		int carton[3][5];
}usuario;
 ```
En el comienzo del programa se realiza el registro de los usuarios utilizando lecturas de ficheros, comparación de cadenas y añadido en los ficheros   

![](https://github.com/aigora/twE105_1920-gran_casino_etsidi/blob/master/Imagenes%20wiki/registro.PNG)
Posteriormente se seleccionaría el juego que se quiere jugar y ese se ejecutaría  
Al final del código se encuentra la escritura de los datos en el fichero, incluyendo los saldos que hayan sido modificados. Este proceso se ha alcanzado almacenando en un vector de estructuras todos los datos del fichero y posteriormente ir buscando aquellas componentes del vector que compartan nombre, apellidos y contraseña(mismo usuario). A continuación se ha impuesto que el saldo de esa persona en el nuevo vector sea el que se ha modificado durante la partida `modif[i].saldo=persona[j].saldo;`   
  También se ha añadido una función que implementa saltos de lineas simulando el comando system(cls) que no utilizamos para que el código fuese portable en diferentes sistemas operativos  

```

	void espacios(int n)
	{	int i;
		for(i=0;i<n;i++)
		{	printf("\n");
		}
	}  
```
