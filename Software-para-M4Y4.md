M4Y4 es un robot multi-modo de 4 motores y 4 servomotores. Permite movimientos de muchos tipos y precisa de un software que lo coordine.


# Firmware
Llamamos "firmware" a la programación hardware de la FPGA. Está pensada de tal manera que recibe por el puerto serie unos datos con un formato que entienden ambos extremos de la comunicación. La FPGA lo procesa y orquesta los actuadores en función de eso.
Debemos cargar el programa en la FPGA mediante [icestudio](https://github.com/FPGAwars/icestudio).

# Software
Para crear comportamientos en el robot, tenemos que enviarle el estado que queremos del PC al robot.  
Por suerte, tenemos una librería llamada "maya.py". Esta nos abstrae de la comunicación serial y formateo de las tramas que se envían al robot y nos lo simplifica como un mensaje a rellenar (con diversos campos) y enviándolo con un método tipo "send".

Aquí se puede ver un ejemplo de código de uso de la librería:

```
import maya, time

if not maya.connect():
    print("Error: connection with MAYA failed!")
    exit(1)
print("Conected\n")

config = maya.RobotConfig
config.frontRightSpeed = 7 # Max velocidad
config.frontLeftSpeed = 7 # Max velocidad
config.rearRightSpeed = 7 # Max velocidad
config.rearLeftSpeed = 7 # Max velocidad
    # Aqui puedes rellenar el resto de campos (angulos etc)
maya.sendConfig(config)

time.sleep(4)

config = maya.RobotConfig
config.frontRightSpeed = 0 # Parado
config.frontLeftSpeed = 0 # Parado
config.rearRightSpeed = 0 # Parado
config.rearLeftSpeed = 0 # Parado
    # Aqui puedes rellenar el resto de campos (angulos etc)
maya.sendConfig(config)

maya.disconnect()

```

En este ejemplo, el robot se mueve a velocidad máxima durante 4 segundos y después se detiene.
Después se cierra la conexión con el robot y termina el programa.

## Teleop
Para las pruebas del robot, hemos realizado diferentes programas para tele-operarlo, haciendo uso de la librería anterior.  
Estos programas también puede servir de ejemplo para ver como funciona la librería.
Como el robot es realmente versátil, hemos hecho varios programas para tele-operar el robot siguiendo distintas mecánicas de movimiento,
aún así existen más.
### Teleop-Diferencial
En este ejemplo, podemos manejar el robot en modo diferencial. Este es el método de tracción usado en los tanques. Velocidad izquierda y velocidad derecha. Controlamos el avance y el giro usando las teclas típicas [A W S D].
### Teleop-Diferencial-GiroHolonómico
En este ejemplo, podemos manejar el robot en modo diferencial con la diferencia es que hace un giro holonómico perfecto. En el tipo de movimiento anterior como la fricción de las juntas tóricas es muy grande, no giraba correctamente en cuanto tenía un poco de peso encima.
### Teleop-Ackermann
En este ejemplo, podemos manejar el robot en modo Ackermann. Este es el modo de movimiento de un coche convencional. Dos ruedas delanteras direccionables y las traseras fijas. En este caso es tracción a las 4 ruedas. 
### Teleop-Vectorial
En este ejemplo, podemos manejar el robot en modo Vectorial. Este es el modo de movimiento nos permite desplazar el robot en cualquier dirección sin cambiar la orientación de la base. Esto se hace moviendo todas las ruedas de manera paralela hacia la dirección deseada y avanzar.