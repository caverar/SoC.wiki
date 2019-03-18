A continuación se procede a describir el funcionamiento del Hardware del sistema

# SoC
La consola consta de un System on Chip, basado en el bus whisbone, que utiliza como maestro, el procesador LM32, y consta de 6 periféricos, de los cuales 3 de ellos utilizan interrupciones. El siguiente diagrama representa gráficamente el sistema.

![](https://github.com/caverar/SoC/blob/master/Documentacion/SOC.PNG)

# LM32
El procesador utilizado en este SoC, corresponde a un softprocessor de 32 bits, que corre en este caso a 100Mhz. Cuenta con una BIOS que es gestionada por LITEX, esta BIOS se encarga de cargar e iniciar la ejecución del programa que se desea ejecutar, mediante el periférico UART desde un PC, usando LITEX server.

Este procesador soporta hasta 32 periféricos con interrupciones, de los cuales cada periférico puede tener varias interrupciones. En este caso en particular, se utilizan 6 interrupciones. una para el periférico UART, una para el periférico SD, y 4 para el periférico de botones (una para cada botón).   


***

# Periféricos Diseñados
A continuación se describen los periféricos que fueron desarrollados desde 0, para el control de los diferentes módulos externos.

## Buttons

Este periférico es el que se encarga de recibir la información de los botones externos. Cuenta con 4 entradas externas correspondiente a la señales de cada botón. Cuenta con 4 señales de interrupciones junto a 1 registro de lectura.A continuación muestra un diagrama del periférico. 

![](https://github.com/caverar/SoC/blob/master/Documentacion/Buttons.PNG)

Cada una de las 4 señales de entrada cuenta con un circuito anti rebote, después la señal resultante es almacenada en el registro data del periférico y ademas pasa en paralelo a un detector de flancos de subida. Cada vez que hay un flanco de subida, se habilita la señal de interrupción.

Ademas existe dos registros que son creados automáticamente por LITEX, el primero corresponde a una mascara que permite habilitar que interrupciones del periférico se desean usar, el segundo corresponde al registro de atención de interrupciones, cada vez que hay una interrupción este registro se modifica en la posición correspondiente a la señal que genera la interrupción.

***

## SD

Este periférico se encarga de gestionar la comunicación entre el procesador y la tarjeta SD, es en ultimas un periférico SPI, con la particularidad de tener control total sobre la señal de CS, ademas de poderse trabajar a través de interrupciones. Este periférico manda información de forma continua a menos de que se le indique lo contrario, es decir que permite enviar dos mensajes seguidos sin tener que poner en 1 la señal CS. A continuación se muestra un diagrama del periférico.
 
![](https://github.com/caverar/SoC/blob/master/Documentacion/SD.PNG)

El periférico cuenta con tres salidas y una entrada externas, correspondientes al bus de comunicación SPI. Cuenta con 5 registros, 2 de lectura y 4 de escritura, ademas tiene una señal de interrupción.

### Registro EnableRegister:
Tipo: Escritura
Este registro de 1 bit sirve para activar  o desactivar el periférico, 1 para activar 0 para desactivar.

### Registro EnableCSRegister:
Tipo: Escritura
Este registro de 1 bit sirve para activar la señal de CS, 1 para activar, 0 para desactivar. Cada vez que se modifique esta señal, el periférico esperara al próximo inicio de trama para modificar la señal CS, con tal de garantizar que toda la información sea enviada correctamente.  

### Registro InputDataRegister
Tipo: Lectura
Este registro de 8 bits almacena la ultima trama de datos que llego por el bus SPI. 

### Registro OuputDataRegister
Tipo: Escritura
Este registro de 8 bits almacena los datos que serán enviados en el próxima trama de datos.

### Registro DataClockRegister e Interrupción DataClock
Tipo: Lectura

Esta señal se encuentra almacenada en un registro, y ademas entra en un detector de flancos de bajada, para generar interrupciones. El objetivo de esta señal es decirle al procesador que es el momento de leer los datos que llegaron y escribir los datos que se enviaran en la siguiente trama. De esta manera se evitan problemas de sincronización, y ademas se facilita la programación del software que desarrolla la comunicación con la tarjeta micro SD.

### Registros internos de entrada y salida
Corresponden a los registros de corrimiento que almacenan la información que llega, y organizan la información que se envía.

### Maquina de estados
Su tarea consiste en general una señal de reloj de 400KHz para la comunicación con la tarjeta SD, ademas se encarga del control del bus SPI, según el estado de los registros Enable y EnableCS.


***

## Video
Este periférico se encarga de la comunicación con la pantalla, a través del protocolo SPI. por medio 5 salidas externas. El periférico es capaz por si solo de inicializar la pantalla, y mostrar una organización de tiles determinada, según el estado de sus registros internos. Es decir que el procesador solo debe decirle al periférico que tile colocar en que posición de la pantalla. A continuación se muestra su diagrama. 

![](https://github.com/caverar/SoC/blob/master/Documentacion/Video.PNG)

Este periférico cuenta con un único registro de 14 bits llamado TilesControlRegister. Este registro permite colocar un tile determinado en alguna de las 320 cuadriculas de la pantalla. 

Este periférico cuenta con los siguiente bloques

### MMCM 
Es un bloque de instancia primitiva de la FPGA, que permite generar señales de reloj con frecuencias que no se podrían obtener mediante un divisor de frecuencia convencional, permite ademas tener un latencia muy pequeña entre la señal de reloj maestro y la señal de salida. En este caso se utiliza para generar una señal de 12.5MHz de alta precisión, la cual corresponde a la señal de reloj de la comunicación SPI.

### Registro de inicialización
Contiene todas las instrucciones de inicializaon de la pantalla. Este registro es incilizado cada vez que se carga el diseño en la FPGA.

### Registro de forma de Tiles
Contiene los 32 tiles que se utilizan en ejecución del juego. Este registro también es incializadó al cargar el diseño a la FPGA.

### Registro de Posición de Tiles
Corresponde a un arreglo de 320 posición de memoria. Cada posición de memoria indica que Tile se debe ubicar en esa posición el pantalla. Este registro es modificado por el procesador de forma indirecta, utilizando de intermediario el Registro TilesControlRegister, el cual contiene la información del dato y la dirección en el arreglo.

### Maquina de estados
Se encarga de realizar el proceso de inicizalizacion de la pantalla. Una vez terminado organiza los datos presentes en los registros de forma de Tiles y posición de Tiles, para ser enviados de forma continua, generando la imagen deseada.

 

***


## Audio
Este periférico es el que se encarga de reproducir la banda sonora y los efectos de sonido del videojuego, consiste en dos sintetizadores de audio, junto a una seria de registros y una salida I2S, tiene tres salidas externas correspondientes a las conexiones del protocolo I2S. A continuación se presenta su diagrama. 

![](https://github.com/caverar/SoC/blob/master/Documentacion/Audio.PNG)

Este periférico cuenta con tres registros de escritura y no maneja interrupciones. Es capaz de reproducir dos pistas de forma simultanea, una correspondiente a la banda sonora, y otra a los efectos de sonido. La banda sonora debe ser cargada por el procesador, leyéndola de la tarjeta SD, mientras que los efectos de sonidos no es necesario cargarlos.
A continuación se describen sus registros:

### Registro InitilizationEnableRegister
tipo: escritura
Este registro de 1 bit habilita o deshabilita la modificación del registro SoundTrack por parte del procesador.
### Registro SoundTrackInitilization
tipo: escritura
Este registro de 16 bits, sirve para modificar la información almacenada en el registro SoundTrack. Los primeros 8 bits mas significativos corresponden a la dirección dentro del registro SoundTrack, mientras que los 8 menos significativos, corresponden al dato que se quiere almacenar.

### Registro AudioControlRegister
tipo: escritura
Este registro permite controlar la reproducción de las pistas. Si el bit mas significativo esta activo, entonces la banda sonora almacenada en el registro SoundTrack se reproduce de forma cíclica. Por otro lado un flanco de subida en el segundo bit mas significativo hará que se reproduzca una sola vez un efecto de sonido, que puede ser seleccionado con los 2 bits menos significativos, siendo el 0 para ninguna pista, y 1,2,3 para los efectos de sonido almacenados en los registros internos del periférico. 

A continuación se describen los bloques internos del periférico

### MMCM 
Al igual que el utilizado en el periférico de Vídeo, genera un señal de reloj estable. En este caso de un frecuencia 1411200Hz, siendo esta frecuencia la que se requiere como reloj para la comunicación I2S. Este valor se calcula como el producto de la frecuencia de muestreo(44100Hz), la profundidad de bits (16) y el numero de canales(estereo=2).

### SoundTrackRegister
Almacena la banda sonora, la cual debe ser previamente cargada por el procesador, de la forma en que se describió anteriormente. La banda sonora es almacenada en 8 bits, 4 bits para cada canal, los cuales serán la entrada del sintetizador 2.

### Track 1,2,3 Register
Estos tres registros almacenan pequeñas pistas de 8 bits(4 bits por cada canal), las cuales corresponden a los efectos de sonido que se reproducen durante el juego. la salida de datos de estos tres registros se pasa por un multiplexor controlado por la maquina de estados al sintetizador 1.

### Sintetizadores
Los bloques sintetizador 1 y sintetizador 2, corresponden a un sintetizador estéreo, capaz de reproducir 15 notas de la escala musical a través de ondas cuadradas. La equivalencia en notas de piano seria desde un A3(La 3) hasta un B4 (Si 4). Este sintetizador funciona a un tempo constante no modificable, de 300bpm, equivalente a 5 notas por segundo. Las notas son producidas con una profundidad de bits de 16, lo que implica 32 bits po ara los dos canales.

### Sumador 
Este bloque corresponde a un doble sumador de dos entradas, Le llegan las salidas de 32 bits de los dos sintetizadores, y el sumador suma los 16 bits mas significativos de una entrada con los 16 bits mas significativos de la otra entrada, y los 16 bits menos significativos de una entrada, con los 16 bits menos significativos de la otra entrada, lo que es equivalente a sumar el canal izquierdo y el canal derecho por separado.

### Shift Register
Este registro de corrimiento, se encarga de convertir los datos paralelos de la salida del sumador, en datos en serie, listos para ser enviados por la salida I2S_DATA. Este registro es sincronizado por la maquina de estados.

### Maquina de estados
Este bloque se encarga de controlar las direcciones de entrada de los registros de encaminamiento, el multiplexor de las pistas de efectos de sonido, y el registro de corrimiento a la salida I2S_DATA. Ademas genera la señal I2S_WS, todo a partir del estado del registros de Control "AudioControlRegister". Lo que tiene como resultado, la correcta reproducción de las pistas en el modulo DAC I2S.