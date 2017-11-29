## Hardware

Para el proyecto se utilizó una placa Discovery STM32F100 con una capcidad alta de procesamiento, acoplada, según la página oficial de ST con timers de 16 bits. Esta placa incluye un control de motor con timer de 1.2μs, junto con un conversor ADC de 12-bits para aplicaciones industriales.
La idea central tras la definición de este proyecto consiste en diseñar una unidad microcontroladora MCU, donde se le pueda acpoplar la interfaz de programación del sistema utilizando una Onion Omega 2+. La ventaja de la utilización de losMCU radica en la capacidad de incorporar periféricos para propositos específicos, en los que ultimamente tiene auge el internet de las cosas. La ventaja de utilizar esto frente a computadoras reales radica en los bajos costos de integración de estos dispositivos, laversatilidad al utilizarlos, poco consumo energético entre otras. 

La palca que utilizamos en el proyecto se basa en la arquitectura ARM Cortex, arónimo que significa Acorn RISC Machine, architecture of a Reduced Instruction Set Computer (RISC). Una arquitectura basada para la implemenatción de sistemas computacionales o embebidos. Estos procesadores se clasifican en 3 estructuras distintas dependiedo del proposito al que requieren ser utilizadas, estas son:

* ARM Cotex-M.
* ARM Cortex-A.
* ARM Cortex-R.

Cada una de estas arquitecturas presenta sus propias ventajas dependiendo del proposito por el cual se diseña el sistema embebido.

### Cortex-M: 
Son arquitecturas diseñadas para ser utilizadas en aplicaciones que requieren poco espacio y bajo consumo de potencia. Se diseñan especialmente para ser diseñados como procesadores deterministicos y de procesamiento de tiempo real. M hace referencia a micontrolador.

### Cortex-A: 
Es una arquitectura diseñada para alto rendimiento. Este tipo de procesadores estan diseñados para ejecutar apliaciones, de aquí la denominación A.

### Cortex-R: 
Estos procesadores se diseñan con especial énfasis en la reslución de problemas de tiempo real. Este tipo de procesadores ofrece gran rendimiento donde se hace necesario que se de cofiabilidad, tolerancia a fallos y respuestas determinísticas a probemas reales. 

En el caso del proyecto E-Sense las especificaciones y limitaciones del proyecto requerían que se utilizara un procesamiento en tiempo real para resolver tareas hardware-software de bajo consumo. Teniendo esto presenta la arquitectura que se asemejaba de forma más próxima a los requerimientos del proyecto era la basada en la arquitectura STM32. Los STM32 son una familia de microprocesadores diseñados para aplicaciones embebidas, se basan en microcontroladores de 32 bits. La arquitectura de STM32 se divide a su vez en otras arquitecturas de subfamilias de la arquitectura M, con distintos diseños y aplicabilidades. El microprocesador utilizado es uno basado en la categoría STM32F100, esta hace parte de la serie F de ST que fue la primera familia de MCU a incorporarse en el mercado.La ventaja de estos dispositivos en aplicaciones hardware radica en que estos integrados ya tienen incorporados varios periéricos de comunicación, necesarios para comunicarse con otros dispositivos. Entre estos podemos encontrar protocolos como i2c, SPI, UART, ADC, que permiten la interacción entre perifericos para la programación de tareas específicas.  

Las especificaciones para la familia F1 son:
STM32F1 	ARM Cortex-M3 	2.0 to 3.6 	24 to 72 	16k to 1M 	4 to 96 	USB 2.0 FS/OTG, CAN 2.0B, FSCM, 3-phase timer, SDIO, Ethernet, HDMI CEC, I2S. En la imagen siguiente se muestra la representación del diagrama interno de la STM32F1:

![Representación del diagrama interno de la STM32F1 ](http://www.eeworld.com.cn/uploadfile/qcdz/uploadfile/201212/20121210085825854.jpg)

## Software

Para la parte de control de sistema operativo se integró al dispositivo el Onion Omega 2+, encargado de las operaciones y ejecuciones de taeas destinadas a los dispositivios hardware.

![](https://www.board-db.org/news/wp-content/uploads/2016/09/omega2-1024x536.jpg) 

La omega es un hardware orientado al desarrollo de plataformas, esta trae incorporada con sigo WIFI y un sistema operativo completo funcional de Linux. Su principal objetivo se orienta a desarrollo de plataformas de internet de las cosas. Sus especificaciones son las siguientes:

### Especificaciones base de operación

Procesador Qualcomm Atheros AR9331 SoC.

Componentes On-board:
    400 MHz MIPS 24Kc Big-Endian Processor
    64MB of DDR2 RAM running at 400 MHz
    16MB of on-board flash storage
    Support for USB 2.0
    Support for Ethernet at 100 Mbps
    802.11b/g/ WiFi at 150 Mbps

### Conectividad

The Omega also has the following:

    18 GPIOs digitales 
    Protocolo UART
    Suporte SPI
    Suporte  I2S

La idea detrás de la utilización de la omega radica en la capacidad de procesamiento y la utilización de un sistema operativo para poder procesar los datos, con este esquema las tareas hardware se ejecutan por la STM32F1 por el esquema de microprocesador, mientras que as operaciones aritméticas se controlan por medio del sistema operativo. Esto pudo levarse acabo gracias a la facilidad que presenta la omega para hacer cross compilación y tener a capacidad de ejecutar librerías de C- C++. Con esto se comunican la omega junto con la STM utilizando un protocolo serial en donde la omega tenga acceso a las variables que recibe la STM y así poder lograr el procesamiento de los datos de una forma más eficiente y compacta.

# Esquema de funcionamiento general del dispositivo

![](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/ss.png?raw=true)



