# Modelado de la Gafas

En este caso se utilizó blender para  modelar la parte física del prototipo y del posible diseño del producto final. En la imagen se muestra la incorporación del modulo de sensado en RF para la parte frontal del usario. Vista frontal de los lentes:

![GafasF](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/%C3%ADndice.jpeg)

Vista trasera del dispositivo:


![GafasB](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/%C3%ADndice2.jpeg)

# Modelado Pulsera

El propósito de la pulsera es permitir la medición de distancia entre el usuario y los obstáculos o abismos presentes en el suelo o a la altura de la cintura del usuario. La pulsera cuenta con un sensor de ultrasonido. 

![Pulsera](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/Captura%20de%20pantalla%20de%202017-11-29%2009-25-28.png)

# Diagrama de estados de los periféricos

En el caso de los periféricos utilizados se hicieron esquemas de funcionamiento para hacer más versatil su incorporación al esquema de trabajo del prototipo. En la imagen siguiente se muestra un diagrama de estados que ejemplifica el funcionamiento del modulo LCD. En este se emplea un estado de no inicialización en donde no se llaman ninguno de los componentes necesarios para ejecutar el modulo. Una función de encendido inicia el modulo, no obstante solo funciona como un esquema de inicio debido a que no se le generan instrucciones a la pantalla. En el siguiente item, ya que la LCD se encuentra en un estado funcional de encendido, es posible que reciba los comandos de escritura generados por el usuario.

## LCD
![](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/Screenshot%20from%202017-11-29%2008-56-12.png?raw=true)

Para el motor el modelamiento es más sencillo, estenecesita la inicialización de su modulo de funcionamiento y la entrada de una señal de control PWM que cambie la potencia de funcionamiento del dispositivo.

## Motor
![](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/Screenshot%20from%202017-11-29%2008-56-56.png?raw=true)

Para el ultrasonido se es necesario utilizar la señal de inicialización, luego un comando que indique la lectura, seguido de otro que reciba el dato de la ejecución de la función. Esto se ilustra como sigue:

## Sensor de ultrasonido

![](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/Screenshot%20from%202017-11-29%2008-57-33.png?raw=true)