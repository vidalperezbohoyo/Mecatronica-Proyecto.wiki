# Primeras ideas del diseño del robot 

![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/idea_rover.jpeg?raw=true)

## Concepto
La idea es que nuestro robot pueda hacer cualquier tipo de configuración de movimiento posible (diferencial, Ackerman, vectorial y omnidireccional).
 
## Tipo de ruedas 

Las ruedas se podrían ver como un cilindro con una ranura donde insertar una junta tórica (goma que permite mejor agarre), además tendrá una inserción donde poder alojar el eje del motor. Para asegurar que el eje se mantendrá firmemente unido a la rueda, hacemos un hueco para insertar una tuerca y otro por donde introducir el tornillo que apretará el eje. 

![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/dise%C3%B1o_rueda_rover.jpeg?raw=true)
## 

# Comenzando con el diseño del robot
Vamos a empezar diseñando la rueda porque es el modelo más sencillo. A partir de ahí iremos construyendo el resto del robot.
## El primer modelo 3D: La rueda
Lo primero que tenemos que hacer es tener claro como va a ser nuestra rueda y crear un diseño 2D con todas las medidas necesarias para llevarlo al 3D.

![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/rueda.png?raw=true)

![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/Rueda.gif?raw=true)

## Abraza motor
Para unir el motor al resto del robot tenemos que diseñar una pieza, la cual sostendrá el motor con unas bridas.
### Boceto inicial 
![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/primer_dise%C3%B1o_abraza_motor.jpeg.PNG?raw=true) 

### Version 1.0
![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/img_abraza_motor_v1.JPEG?raw=true)

Esta es la primera versión que hicimos. Tenía hueco para dos bridas y para 4 tornillos que lo unirían con la siguiente etapa.  
**Contras:** Como no tenía tope, se deslizaba y el motor rotaba un poco sobre sí mismo (Incluso con ambas bridas apretadas al máximo).

### Versión 2.0 

![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/imagen_abraza_motor_v2.JPEG?raw=true)

Añadimos una extensión que mediante un tornillo fija el motor, ya no rota ni se traslada.

**Contras:**  
1. Nos percatamos que con una brida era suficiente, puesto que no se movía nada. 
2. 4 tornillos para fijar la siguiente etapa era excesivo.
3. La ranura de la tuerca solo abrazaba la tuerca por 2 lados haciendo que la tuerca no se quedara bien en su sitio y rotase sobre sí misma, esto hacía imposible sacar el tornillo (Nos pasó). 

### Versión 3.0 (Definitivo)

![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/img_abraza_motor_v3.JPEG?raw=true) 

Le quitamos uno de los dos huecos de brida y solo dejamos 2 tornillos en diagonal para maximizar la fuerza. Además, las tuercas ya están abrazadas por 4 de sus 6 lados, esto resulve el problema de rotación sobre sí misma.

### Plano versión final

![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/abraza_motor_medidas.png?raw=true)

## Abraza motor-Rótula
Esta pieza unirá la pieza anterior con la base del robot y el servomotor a través de un eje (tornillo) que permitirá el giro de la rueda en un rango de 180º. 
### Pieza impresa

![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/pz_abrazamotor-rotula.JPEG?raw=true)

### Pieza montada

![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/abrazamotor-rotula_montada.JPEG?raw=true)

### Plano
![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/abrazamotor-rotula.png?raw=true)

# Control del robot 
El control del robot lo vamos a hacer remotamente a través de una conexión Bluetooth entre el ordendor y el mando de la PS4, con un remapeo de botón a tecla. Luego, según la tecla pulsada la librería maya enviará por Serial modo y valor a nuestra placa Alhambra II.  
El cerebro del robot será una FPGA Alhambra II y la programamos vía IceStudio.  
El objetivo es usar un bloque de IceStudio que nos permite usar un pin como Rx (recepción) serial, y leer los byte enviados (bus de 8bits).
Para que la comunicación tenga sentido, necesitamos crear un protocolo que con sólo 8bits de información sea capaz de codificar el estado del robot.

# Protocolo
El protocolo está pensado para usarse sobre Serial. Enviado byte a byte. El receptor no necesita de varios mensajes para entender la orden. Toda la información mandada esta codificada en 8 bits.
## Como funciona el protocolo
![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/1887bb94c59ed9a4a8a0c95c2dabe15774644167/imagenes/protocolImg.jpg)
