# Software Implementado en la Omega

# Protocolo Chibios/HAL/I2C implementado para el STM32



![I2C](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/I2C.PNG) 

### Proceso de creación de software

La implementación de software usando el sistema Chibios/HAL para el RT-STM32F100 fue tomado de la carpeta Chibios_17.6.2/testhal/STM32F1xx/I2C para la creación de las librerías requeridas para el uso del LCD y el sensor Ultrasonido. Dentro de la carpeta Chibios_17.6.2/demos/STM32/RT-STM32F100-DISCOVERY se encuentra una carpeta llamada userlib, dentro de ella dos carpetas llamadas include y src, en la cual se agregan los archivos .h y .c respectivamente para la creación de nuevas librerías que permitan manejar los procesos de los periféricos usados. En nuestro proyecto tenemos dos librerías llamadas lcd y SFR02main, que son usadas para la creación del ejecutable que es ejecutado en la omega para programar el STM32. Las rutas para las librerías creadas deben ser modificas en el main.c para que el programa reconozca las funciones del lcd y sfr02. Los archivos user.mk y userconf.h dentro de Chibios_17.6.2/demos/STM32/RT-STM32F100-DISCOVERY/userlib deben ser modificados para que las direcciones de las nuevas librerías se carguen a la compilación.


# Protocolo Chibios/HAL/UART implementado para el STM32

## Controlador de la maquina de estados

![UART](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/UARTSM.PNG) 

## Maquina de estados de transmisión

![UART](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/UARTSM_REC.PNG) 

## Maquina de estados de recepción

![UART](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/UARTSM_TRAN.PNG) 


# Protocolo Chibios/HAL/PWM implementado para el STM32

## Controlador de la maquina de estados

![UART](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/PWM.PNG) 

# Problemas de Software

## Problemas con el I2C en la LCD

![I2C](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/funcionamiento_arduino.png)

![I2C](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/resultado_stm32.png)

![I2C](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/WhatsApp%20Image%202017-11-24%20at%209.36.36%20PM.jpeg)
