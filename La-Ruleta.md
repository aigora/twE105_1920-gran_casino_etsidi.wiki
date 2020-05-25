# ¿Cómo funciona la Ruleta?
Como el resto de juegos, todas las funciones de la máquina tragaperras se encuentran en la librería `Maquina_tragaperras.h`. Las funciones y sus prototipos son los siguientes:
* `int aleat(int minimo, int maximo)`: es una función que genera números aleatorios (está explicada en la página de inicio).
* `void vueltas(int rodillos[3][3], int filas, int columnas)`: el principal objetivo de esta función es crear la matriz de números aleatorios comprendidos entre el 0 y el 7. Cada columna de esta matriz representa lo que sería un rodillo de una máquina tragaperras.