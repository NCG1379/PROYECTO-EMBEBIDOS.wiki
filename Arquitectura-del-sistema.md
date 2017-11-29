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
Es una arquitectura diseñada para alto rendimiento. Este tipo de procesadores estan diseñados para ejecutar apliaciones, de aquí la denominaciónA.

### Cortex-R: 
Estos procesadores se diseñan con especial énfasis en la reslución de problemas de tiempo real. Este tipo de procesadores ofrece gran rendimiento donde se hace necesario que se de cofiabilidad, tolerancia a fallos y respuestas determinísticas a probemas reales. 

