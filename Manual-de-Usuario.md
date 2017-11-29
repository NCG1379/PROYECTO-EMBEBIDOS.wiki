# SenGlasses

Las gafas y pulsera que utilizan el sonar y vibraciones para brindar la mayor movilidad a las personas con discapacidad visual.

## Modo de funcionamiento

### Gafas

El usuario debe colocarse las gafas de tal manera que el sensor quede apuntando hacia el frente del individuo. Las gafas permiten un rango de sensibilidad obtenido de una modelación logarítmica, de tal forma que a grandes distancias no se sienta muy fuerte las vibraciones del motor.

* **Sensibilidad Alta**: Este rango está entre el 1.5 m y los 16 cm de.
* **Sensibilidad Media**: Este rango está entre el 4 m y los 1.5 m de.
* **Sensibilidad Baja**: Este rango está entre el 6 m y los 4 m de.

En estos rangos las sensibilidades altas van a presentar una vibración mayor indicando la proximidad con objetos y a baja sensibilidad el motor podría no presentar ninguna vibración.


### Pulsera

El usuario debe colocarse la pulsera, tal que, el el sensor quede apuntando hacia el frente del individuo al mover los brazos el sensor será capaz de sensar el suelo y parte del frente para detectar obstáculos. Las gafas permiten un rango de sensibilidad obtenido de una modelación logarítmica, de tal forma que a grandes distancias no se sienta muy fuerte las vibraciones del motor.

* **Sensibilidad Alta**: Este rango está entre el 1.5 m y los 16 cm de.
* **Sensibilidad Media**: Este rango está entre el 4 m y los 1.5 m de.
* **Sensibilidad Baja**: Este rango está entre el 6 m y los 4 m de.

En estos rangos las sensibilidades altas van a presentar una vibración mayor indicando la proximidad con objetos o abismos.

### Zona Muerta

Cuando el sistema no detecta nada en el sensor de las gafas y la pulsera envía unos pulsos para indicar al usuario que el sistema sigue funcionando. 

### Recomendaciones de uso E-Sense

Se recomienda a los usuarios almacenar este producto fuera del sol, en condiciones de humedad bajas y tempeatura ambiente. No se recomienda la utilización del sensor en épocas lluviosas ya que se podría ver afectada la integridad del sensor y su funcionamiento futuro. Abstengase de hacer actividades de alto riesgo al utilizar el sensor, esto incluyen deportes extremos y de alto contacto. 


### Problemas de ejecución del sistema
Al utilizar E-Sense pueden en ocasiones ocurrir algunos errores o malas calibraciones del producto, ante estos casos se cuenta con una función de calibración por parte del sensor SRF02 que corregirá las fallas que puede tener el sistema de medición ante ciertas condiciones. Dada la necesidad de que el comando de medición sea corregido, se cuenta con una interfaz lcd que le permitirá al técnico comprobar la calibración del sistema. 

Las mediciones, debido a que se basan en u sonar ultrasonido pueden tener ligeras variaciones que dependen en mayor o menor medida de las condiciones climáticas y la temperatura del entorno. Ante esto se cuenta con un margen de variación aproximado de v = 331m/s + 0.6m/s/C * T, que es la variación de la propagación del sonido a cambios de temperatura.

Bajo efectos de humedad altos, se espera que la precisión del sensor disminuya, es decir que la atenuación que puede sufrir el sonido al propagarse se ve afectada por la humedad relativa del entorno.

Existen ciertas superficies y materiales en donde la capacidad reflectiva de la onda acústica puede verse afectada, afectando en estos casos la medición, o en muchas cosas anulando la capacidad del módulo ultrasonido de detectar distancias en estos entornos. 

Para lugares con alta resonancia armónica el sensor se vería afectada al contamnarse la señal detectora, en otros casos poco comnes el sensor puede sufrir complicaciones si señales de la misma frecuencia se interceptan a la entrada dek sensor.

Es importante destacar que las mediciones que hace el sensor varían cuando la persona se encuentra en vehículos de alto movimiento debido al efecto doppler, acortando o alejando las medidas reales del sensor.


### Contacto

Para inconvenientes, sugerencias o reclamos, por favor contactar al equipo técnico presente al comienzo de la wiki.



### Preguntas frecuentes

¿Por qué E-Sense muestra lecturas erroneas?
- En ocasiones el sensor de medición de ultrasonido puede descalibrarse ocasionando fallas en la detección de distancias, en estos casos el sensor se autocalibra al reiniciarse, en caso contrario puede ser necesario contactar al equipo técnico para una mejor orientación. Para ciertas condiciones mencionadas en los problemas de ejecución del sistema se muestran otras causas comunes que afectan la propagación de la onda de sonido.

¿ Como variar la vibración de los motores en el sistema?
- En este caso la configuración que se le brinda al usuario es permanente para así asegurar que se mantiene una regresión logarítmica de la distancia de los objetos.

¿Donde puedo reparar o reemplazar los compoenentes dañados de mi dispositivo ?
- Los componentes pueden ser costosos y difíciles de acoplar a la arquitectura del sistema, en esas circunstancias se requiere asistencia por parte del personal técnico.

¿Que garantía tiene mi dispositivo?
- El proyecto tiene una garantía de 1 año desde el momento de la compra, cumpliendo con defecto de fábrica.  
