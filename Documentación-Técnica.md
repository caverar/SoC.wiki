A continuación se procede a describir el funcionamiento del HardWare del sistema

# SoC
La consola consta de un System on Chip, basado en el bus whisbone, que utiliza como maestro, el procesador LM32, y consta de 6 periféricos, de los cuales 3 de ellos utilizan interrupciones. El siguiente diagrama representa gráficamente el sistema.

![](https://github.com/caverar/SoC/blob/master/Documentacion/SOC.PNG)

# LM32
El procesador utilizado en este SoC, corresponde a un softprocessor de 32 bits, que corre en este caso a 100Mhz. Cuenta con una BIOS que es gestionada por LITEX, esta BIOS se encarga de cargar e iniciar la ejecución del programa que se desea ejecutar, mediante el periférico UART desde un PC, usando LITEX server.

Este procesador soporta hasta 32 periféricos con interrupciones, de los cuales cada periférico puede tener varias interrupciones. En este caso en particular, se utilizan 6 interrupciones. una para el periférico UART, una para el periférico SD, y 4 para el periférico de botones (una para cada botón).   
# Periféricos Diseñados
## Buttons
![](https://github.com/caverar/SoC/blob/master/Documentacion/Buttons.PNG)
## SD
![](https://github.com/caverar/SoC/blob/master/Documentacion/SD.PNG)
## Video
![](https://github.com/caverar/SoC/blob/master/Documentacion/Video.PNG)

## Audio
![](https://github.com/caverar/SoC/blob/master/Documentacion/Audio.PNG)
# Periféricos Aprovechados
## UART
## Timer



