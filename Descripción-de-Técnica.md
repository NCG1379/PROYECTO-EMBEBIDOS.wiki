# Descripción técnica

Las SenGlasses es un dispositivo que permite censar la distancia que hay del usuario a objetos cercanos de él a través de sensores de ultrasonido los cuales enviaran un tren de 8 pulsos que colisionara con el ente desconocido y retornaran como un pulso el cual tendrá una longitud que sera proporcional a la distancia a la que están los objetos de la persona. Para notificar a la persona acerca de la proximidad de los objetos el controlador verificara si el objeto esta a una distancia inferior a 2 metros, si esta condición se cumple, este emitirá una vibración que tendrá una frecuencia proporcional a la proximidad del obstáculo con los sensores. 


![funcionamiento_sonar](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/SRF02.png)


## Diagrama de Flujo - Detección de Objetos

![Fluxe](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/Diagrama.jpg)

## Sistema de Comunicación mediante vibraciones

El método que utiliza las SenGlasses para poder avisar al usuario de la proximidad del son dos motores mini vibradores de 1.5 V, los motores van a ir ubicados en la mano en diferentes posiciones de tal manera que permita indicar al usuario de que sensor de ultrasonido proviene el aviso, un sensor será para avisar si el sensor de las gafas detecta algún objeto a la altura de la cabeza y otro para avisar de obstáculos o abismos enfrente del usuario.

![Vibrat](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/Vibrator.jpg)

Los sensores debido a que tienen un rango de 6 metros para realizar la medición detectan cambios a una distancia considerable, por lo tanto, en las SunGlasses se implementa una escala logarítmica para que de ese modo los mini vibradores puedan variar la intensidad de la vibración que solo sea muy fuerte cuando el objeto esté cerca.

## Pantalla LCD 16x2

El uso de una pantalla LCD manejada por el protocolo I2C se utiliza para poder ver la información de distancia de los sensores. Además, la pantalla podrá ser usada para la configuración de los sensores para verificar su correcto funcionamiento. 

![LCD](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/LCDI2C.png)


## Consumo de Energía del dispositivo

El dispositivo SenGlasses es un proyecto que reúne las características de unas gafas con sensores y una pulsera basa en el diseño de la pulsera Sunu, que tiene larga duración con más de 10 horas de batería.# 
# 

# Protocolo Chibios/HAL/I2C implementado para el STM32



![I2C](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/I2C.PNG) 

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
