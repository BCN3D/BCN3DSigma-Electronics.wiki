This wiki page explains how to load the **Bootloader** on the BCN3D Electronics Mainboard.

The **Bootloader** is a small program at the beginning of the microcontroller's memory that allows to reprogram the flash memory via the serial port (USB). 

When the microcontroller is assembled in the PCB, it's memory is completely blank. For this reason it is necessary to use the specific manufacturer programmer to load the **Bootloader**. In our case, to load the microcontroller ATmega2560 is recommended using the AVR ISP mkII programmer. You can use more advanced programmers by Atmel or third parties, but this is the most inexpensive and easiest option.

> Another case that may be useful to reload the **Bootloader** is when the microcontroller memory is corrupted and malfunctions are detected. Reloading the **Bootloader** will reset all memory and can solve some random errors. :Exclamation: Loading the **Bootloader** will detele all variables and the information stored in the  non-volatile EEPROM memory.

***

### List of Materials:

+ Computer: preferably with a Linux / UNIX operating system but also works on Windows. You must have an internet connection at least for the first time to download all dependencies locally.
+ Repository with all the files needed. Basically we need the custom **Bootloader** [BCN3D-stk500boot.hex](https://github.com/BCN3D/BCN3D-Utilities/blob/master/Firmware%20uploader%20scripts/Files/BCN3D-stk500boot.hex).
+ AVR ISP mkII programmer with its USB cable.
+ Another USB type B cable for powering the Board.

## Instructions

## Connecting the Board

1. Conectar el cable USB de alimentación desde un puerto del ordenador hasta el conector tipo B de la placa electrónica. 
Se debe de iluminar un LED de color azul indicando que la placa dispone de 5V y un LED de color naranja de forma fija.
 
2. Conectar el otro cable USB desde otro puerto del ordenador hasta el conector del programador AVR ISP mkII. La luz del programador se debe de iluminar de color rojo. 

3. Conectar el cable plano de 3x2 pines del programador AVR ISP mkII al puerto correspondiente junto al microcontrolador de la placa. El cable tiene polaridad. Si se conecta en la posición correcta, el LED del programador se iluminará en verde. En caso contrario, parpadeará de color naranja. 

Alimentación de la Placa | Conexión Correcta | Conexión Incorrecta
---|---|---
![Conectando la placa al USB](https://github.com/BCN3D/BCN3DSigma-Electronics/blob/master/img/IMG_2490.GIF) | ![conectando el programador correctamente](https://github.com/BCN3D/BCN3DSigma-Electronics/blob/master/img/IMG_2491.GIF) | ![Conectando el programador incorrectamente](https://github.com/BCN3D/BCN3DSigma-Electronics/blob/master/img/IMG_2492.GIF)

### Sistemas Linux / UNIX

#### Preparar los archivos necesarios. 

Nosotros utilizamos una Raspberry Pi exclusivamente para realizar esta función debido a su bajo coste y fácil transporte. En 5 minutos podemos mover todo el sistema a cualquier lugar. El proceso también se puede realizar con cualquier distribución *Linux*.

Antes de nada, debes tener instalado `git`. Si no lo tienes instalado, simplemente abre un terminal y escribe:

`sudo apt-get install git`

Ahora ya podemos descargar el script para Unix y los archivos necesarios. Lo hacemos con el siguiente comando:

`git clone https://github.com/bcn3d/bcn3d-utilities.git`

#### Cargar el Bootloader

El script ya viene preparado para instalar todas las herramientas necesarias de manera automática. La primera vez que lo ejecutes, escaneará tu lista de paquetes y te preguntará si quieres instalar los que te falten. Es necesario responder a todo con "y" para que el programa funcione correctamente. Además, si tienes conexión a internet, cada vez que lo ejecutes te preguntará si quieres actualizar el repositorio descargando la última actualización desde **GitHub**.

Navegamos hasta el directorio:

`cd ~/bcn3d-utilities/Firmware uploader scripts/Unix`

y ejecutamos:

`./FirmwareUploader.sh`

Una vez instalados todos los paquetes y actualizado el repositorio, el script pregunta que versión del `Firmware` se quiere cargar en la placa. Esto no importa para cargar el **Bootloader**, así que seleccionamos cualquiera. 

A continuación aparecerá un menú del cual deberemos seleccionar la opción 1. Automaticamente se cargará el **Bootloader** en la placa. Aparecerán barras de progreso y cuando finalice, el LED naranja de la placa electrónica deberá parpadear con una frecuencia de un segundo. Esto indica que se ha cargado correctamente y que está lista para recibir el `Firmware`. 

Podemos repetir el proceso infinitamente desconectando el USB y el terminal de 6 pines del programador y conectando una placa "virgen". Pulsamos 1 seguido de retorno y se volverá a cargar. El tiempo medio de carga por placa es de alrededor de los 5 segundos. 

***

### Sistemas Windows

#### Preparar los archivos necesarios. 

Primero es necesario instalar todas las herramientas de desarrollo para la arquitectura AVR ya que no vienen con el sistema operativo por defecto. Nosotros recomendamos [WinAVR](https://sourceforge.net/projects/winavr/files/). Con este paquete se instalará el compilador, el programador y el depurador además de otros extras. 

Para descargar el pequeño script de Windows y otros archivos necesarios, pulsar sobre [este enlace](https://github.com/BCN3D/BCN3D-Utilities/archive/master.zip). Seguidamente descomprimir. 

#### Cargar el Bootloader

Una vez instalado *WinAVR* y descomprimido el repositorio de *BCN3D-Utilities*, ya podemos empezar a cargar **Bootloaders**.

navegar hasta el directorio dentro del repositorio recien descargado:

`\\BCN3D-Utilities\Firmware uploader scripts\Windows`

Ejecutar el script con click derecho -> ejecutar como administrador.

El script te pregunta si quieres cargar el **Bootloader** o el **Firmware**. 

Escribimos la tecla "B" y pulsamos enter. Nos aseguramos que todo está bien conectado y volvemos a presionar enter. 

El proceso terminará cuando aparezca el mensaje en la pantalla. Volviendo a pulsar enter volvemos a empezar el proceso. 