Esta página explica el proceso de cargar el **Bootloader** en la placa Mainboard del conjunto BCN3D Electronics.

El **Bootloader** es un pequeño programa al principio de la memoria del microcontrolador que permite reprogramar la memoria de programa a través del puerto serie (USB). 

Cuando se ensambla el microcontrolador en la PCB su memoria está en blanco. Por este motivo es necesario utilizar el programador específico del fabricante para cargar el **Bootloader**. En este caso, para cargar el microcontrolador ATmega2560 es necesario emplear el programador AVR ISP mkII. Se pueden utilizar otros programadores más avanzados del fabricante Atmel o terceros, pero esta es la opción más económica y sencilla. 

> Otro caso en el que puede ser útil volver a cargar el **Bootloader** es cuando la memoria del microcontrolador se corrompe y detectamos errores de funcionamiento. Esta carga volverá a reestablecer toda la memoria y puede solucionar algunos errores aleatorios. :exclamation: al cargar el **Bootloader** se eliminarán todas las variables y se borrará la información de la memoria no volátil EEPROM.


***

### Materiales necesarios:

+ Ordenador: puede ser un PC pero es preferible linux
+ Repositorio con los archivos necesarios. Básicamente necesitamos el **Bootloader** [BCN3D-stk500boot.hex](https://github.com/BCN3D/BCN3D-Utilities/blob/master/Firmware%20uploader%20scripts/Files/BCN3D-stk500boot.hex).
+ Programador AVR ISP mkII con su cable USB
+ Cable USB tipo B para alimentar la placa con 5V.

