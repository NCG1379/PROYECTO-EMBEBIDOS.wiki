# Descripción técnica

El dispositivo censara la distancia que están los objetos de la persona a tráves de sensores de ultrasonido los cuales enviaran un tren de 8 pulsos que colisionara con el ente desconocido y retornaran como un pulso el cual tendrá un longitud que sera proporcional a la distancia que están los objetos de la persona. Para notificar a la persona acerca de la proximidad de los objetos el controlador verificara si el objeto esta a una distancia inferior a 2 metros, si esta condición se cumple, este emitirá una vibración que tendrá una frecuencia proporcional a la proximidad del obstáculo con los sensores. 

![funcionamiento_sonar](https://user-images.githubusercontent.com/17690499/29152897-a97a4a18-7d4f-11e7-877c-dc841806562a.png)

De igual modo el seenglasses permite recibir y rechazar llamadas. Esta funcionalidad la hace gracias conexión que se realiza con el celular mediante una aplicación móvil que usa el bluethooth como canal de comunicación, por lo que el sistema al detectar una llamada notificara mediante notas de voz, la persona que lo esta llamando o el numero del cual recibe la llamada, de esta manera se podrá elegir si se desea contestar o rechazar la llamada. Para realizar llamadas, se puede presionar los botones ubicados en el brazalete que activen esta función y mediante el desplazamiento de un cronógrafo ubicado en la parte superior del brazalete, se podrá seleccionar la persona que se desea llamar, para saber que persona o numero se ha seleccionado el senglasses podrá leer el contacto y mediante los audífonos notificarle que contacto ha seleccionado.

![smart_watch](https://user-images.githubusercontent.com/17690499/29152981-466c7fee-7d50-11e7-80e2-0a3b486b07ee.jpg)

## Diagrama de Flujo - Detección de Objetos

![smart_watch](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/Diagrama.jpg)

## Estructura del Código - Sistema de Comunicación basado en las manos

El dispositivo SenGlasses debe tener la característica de comunicación con el usuario, por lo tanto, se va a diseñar un sistema que sea capaz de transmitir la información mediante un código háptico que cumpla con las necesidades básicas del usuario. La solución al problema se observa desde el objetivo de estimular al usuario con leves descargar localizadas y continuas que le permitan identificar lo que está sucediendo en el entorno, tal cual como un ojo envía información continuamente, se debe crear un dispositivo que informe al usuario continuamente acerca de los objetos y sucesos que lo rodean.

![Code_Hand](https://github.com/NCG1379/PROYECTO-EMBEBIDOS/blob/master/Mano.png)

### Los códigos que se pueden observar tienen el siguiente significa:

* F: Front
* T: Top
* R: Right
* L: Left
* N: Null

Algunos códigos como el Braile o el Constanz (código patentado por una colombiana para leer los colores), permiten a las personas con la capacidad visual disminuida leer y entender el mundo a través de estas herramientas, nuestra propuesta es utilizar estímulos eléctricos como los que utiliza nuestro sistema nervioso para comunicarse entre neuronas y de esta manera darle al usuario una herramienta para interpretar las lecturas de la SenGlasses. 

## Consumo de Energía del dispositivo

El dispositivo SenGlasses es un proyecto que reúne las características de unas gafas con sensores y una pulsera basa en el diseño de la pulsera Sunu, que tiene larga duración con más de 10 horas de batería.



