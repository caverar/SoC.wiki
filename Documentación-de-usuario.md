# Consola de videojuegos programable
## Descripción
Este proyecto corresponde a la implementación de una consola de videojuegos, fácilmente programable en C, en una FPGA, mediante la utilización del soft processor LM32, aprovechando el Framework Litex, el cual permite implementar SoC de forma rápida y eficiente.

## Especificaciones
Esta consola posee una pantalla LCD de 2,2 pulgadas, con una resolución de 176x220 pixeles. cuenta con una salida de jack estéreo, 4 botones, y un lector de tarjeta SD, que sirve para almacenar los datos de Audio del videojuego. El sistema es montado en una Tarjeta Basys 3, que cuenta con una FPGA Artyx 7 XC7A35T-1CPG236C de la marca Xilinx. Por otro lado se utiliza una pantalla con un controlador ILI9225, para el audio se utiliza un DAC I2S genérico con salida Jack estéreo, y para la tarjeta micro SD, se utiliza un lector genérico con soporte para 3.3v.

### Modulo DAC
![](https://github.com/caverar/SoC/blob/master/Documentacion/moduloDAC.webp)

### Modulo Pantalla
![](https://github.com/caverar/SoC/blob/master/Documentacion/moduloPantalla.webp)

### Modulo SD
![](https://github.com/caverar/SoC/blob/master/Documentacion/moduloSD.webp)
### Modulo Botones
![](https://github.com/caverar/SoC/blob/master/Documentacion/moduloBotones.jpeg)

## Resumen del Funcionamiento
Este sistema es capaz de ejecutar un juego en 2D, por medio del uso de Tiles. La pantalla es dividida en 20x16 Casillas, y cada casilla puede cargar un Tile entre 32 disponibles, Un tile es una cuadro de 11x11 pixeles, el cual es diseñado utilizando 16 colores. El conjunto de Tiles es cargado cada vez que se realiza la transferencia del archivo .bit a la FPGA. Por otro la SD almacena información de una única pista de audio , que se carga al inicio del sistema. El audio es producido a través de dos sintetizadores de onda cuadrada, cada uno es capaz de producir una nota de entre un total de 15 notas. Uno de los sintetizadores se utilizara para reproducir la banda sonora, correspondiente a la pista de audio que almacena la tarjeta sd, mientras que el otro sintetizador se encarga de reproducir los distintos efectos de sonido que se producen en el transcurso de ejecución del juego 

## Videojuego Desarrollado
Con el motivo de evidenciar el funcionamiento del sistema, se ha desarrollado el videojuego "Tetris"

***

## Descripción del SoC

El SoC consta de un procesador LM32 que controla una serie de periféricos, cada periférico se encarga ya sea del manejo de los módulos externos. o de tareas internas como la espera de tiempos, o la carga del programa. A continuación se explica de forma resumida que hace cada periférico, junto algunas especificaciones generales del procesador.

## Soft Processor
El encargado de ejecutar el videojuego, sera el procesador LM32, un procesador de licencia libre, desarrollado por la compañía Lattice con el fin de ser utilizado en sus FPGA. Este procesador cuenta con un tamaño de palabra de 32 bits, posee una ALU que trabaja con un pipeline de 6 niveles, capaz de multiplicar sin la necesidad de un periférico externo, ademas tiene soporte para interrupciones. Su programación se realiza en el lenguaje C.  

***

## Periféricos
### Timer
Cumple la función de contador para cuando lo requiere el procesador,en este caso en particular, se utiliza el mismo suministrado por defecto por Litex.

### UART
Permite la comunicación entre el procesador y un periférico externo, en este caso en particular, es utilizado para cargar programas en el LM32, el cual por defecto trae cargado un bootloader.
  
### GPIO
Este periférico se utilizara para los botones que realizaran tareas determinadas en el juego. Su acceso solo se dara mediante interrupciones.

### Audio
### Video
### SD

***
# Como programar la consola
A continuación se describe de que manera se puede programar la consola, para desarrollar un videojuego simple, capaz de mostrar 32 tiles diferentes en una pantalla con 320 casillas, reproducir una banda sonora, y tres efectos de sonido, y permitir el uso de 4 botones distintos mediante interrupciones.


  



