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
Permite la comunicación entre el procesador y un periférico externo, en este caso en particular, es utilizado para cargar programas en el LM32, el cual por defecto trae cargado un BIOS que cumple la función bootloader.
  
### Buttons
Este periférico corresponde a las entradas de los botones. Tiene un registros con el estado de los botones, pero tambien genera interrupciones en los flancos de subida de cada botón.

### Audio
Se trata de un sintetizador estéreo de dos canales (dos pistas estéreo diferentes), el cual trae cargado tres efectos de sonido, y tiene un registro para almacenar una banda sonora, si se requiere. El usuario solo tendrá que decirle al periférico si desea reproducir la banda sonora o no(se reproduce de manera cíclica), y cual de los efectos de sonido se quiere reproducir en un momento determinado (Se reproducen una sola vez).

### Video

Este periférico se encarga de incializar la pantalla y graficar los 32 tiles en las 320 divisiones (16x20) que posee la pantalla según el control del procesador. Los tiles se encuentran almacenados en el periférico de forma predeterminada. Sin embargo el usuario podrá modificarlos, modificando un archivo que los contiene almacenados. y volver a realizar el proceso de síntesis. El usuario solo tendrá que decirle al periférico, en que posición se desea colocar un tile determinado, por medio de una función adjunta en el código. 

### SD
Este periférico se encarga de leer los datos de la banda sonora, y con el fin de que el procesador pueda suministrárselos al periférico de Audio. Lo único que se debe hacer es utilizar un editor hexadecimal como por ejemplo HxD, y guardar en la posición 00A0 de la SD, la banda sonora. La cual ocupa un valor fijo de 188 bytes
***
# Como programar la consola
A continuación se describe de que manera se puede programar la consola, para desarrollar un videojuego simple, capaz de mostrar 32 tiles diferentes en una pantalla con 320 casillas, reproducir una banda sonora, y tres efectos de sonido, y permitir el uso de 4 botones distintos mediante interrupciones.

## Modificar recursos del juego
# Audio
Si se quiere modificar la banda sonora, se deberá crear un archivo sin formato hexadecimal de 188 bytes. Cada byte corresponde a las dos notas que se reproducen (1 nota por cada canal) a un tempo de 300bpm. El 0 equivale a un silencio, y las notas correspondientes a los otros 15 términos, pueden ser encontradas en el archivo "Frecuencias Sintetizador.ods" presente dentro de la carpeta Hardware/Peripheral_Audio. Este archivo debe ser cargado en la tarjeta SD, en la posición 00A0, a través de un editor hexadecimal, como por ejemplo HxD.

Por otra parte, si se quieren modificar los efectos de sonido, (lo cual no se recomienda pues lo que están cargados son lo suficientemente versátiles). Se debe modificar los archivos Track1.mem, Track2.mem, Track3.mem, de la misma manera que el archivo de banda sonora, salvo que se puede editar directamente, mediante un editor de código.

Es importante recalcar que si se modifican los efectos de sonido, es necesario volver sintetizar el programa. 

# Imagen

El sistema trae por defecto una serie de tiles que corresponden al videojuego Tetris. Sin embargo si se quieren modificar (lo cual implica una gran cantidad de tiempo pues son 32 tiles, y cada uno tiene 121 pixeles), se debe modificar el archivo  VideoData.mem, presente en la carpeta Hardware/Peripheral_Video. Se puede escoger entre 32 colores para cada pixel. La equivalencia de colores se muestra en la siguiente tabla.

![](https://github.com/caverar/SoC/blob/master/Documentacion/Tabla_colores.PNG)
    
Se recalca que modificar los tiles, implica tener que sintetizar nuevamente.


## Código

Para programar un juego en el dispositivo, se deben dejar las primeras funciones que se encuentran en el void main intactas, de esta manera se harán las inicializaciones de periféricos necesarias para el sistema,a continuación se muestran las funciones que no se deben tocar.

` int main(void){

	//inicializacion de Perifericos
		
	irq_setmask((1<<7)+(1<<8)+(1<<2));
	irq_setie(1);
	Buttons_WB_ev_enable_write((1<<3)+(1<<2)+(1<<1)+1);		
	initSD();
	loadSoundTrackDataFromSD();
	stopSD();	
	putTile( 0,15);
`

A partir de allí, las funciones y variables del juego a programar, se deben ubicar en los archivos juego.h, juego.c.

Ademas de ello se tiene el siguiente listado de funciones que permiten reproducir Audio, o modificar la imagen

* puTile(address,tile) : Ubica el tile dado en la dirección especificada
* wait_ms(time) : Espera un tiempo en ms
* wait_ns(time) : Espera un tiempo en ns
* playSoundTrack(): Inicia la reproducción cíclica de la banda sonora
* stopSoundTrack(): Detiene la reproducción cíclica de la banda sonora
* playSoundEffect(Track): Reproduce el efecto de sonido seleccionado (valores de 1 a 3)


Por ultimo, el código que se quiera ejecutar en los botones, se debe añadir en el isr.c donde se marca cada botón.

De esta manera se tiene una manera simple de implementar un videojuego básico en este sistema





