# Consola de videojuegos programable
## Descripción
Este proyecto corresponde a la implementación de una consola de videojuegos, fácilmente programable en C, en una FPGA, mediante la utilización del soft processor LM32, aprovechando el Framework Litex, el cual permite implementar SoC de forma rápida y eficiente.

## Descripción del SoC
![](https://github.com/caverar/SoC/blob/master/Documentacion/Diagrama%20WH.png?raw=true)

El SoC consta de un bus Wishbone, que comunica al maestro del sistema que se indica de color rojo (LM32), con sus eslavos que se indican de color azul (periféricos). Ademas el periférico AudVid controla a los tres Subperiféricos, que se indican en verde. Estos Subperiféricos, junto al periférico GPIO, corresponden a los medios de interacción del sistema con el usuario.