M4Y4 es un robot multi-modo de 4 motores y 4 servomotores. Permite movimientos de muchos tipos y precisa de un software que lo coordine.


# Firmware
Llamamos "firmware" a la programación hardware de la FPGA. Está pensada de tal manera que recibe por el puerto serie unos datos con un formato que entienden ambos extremos de la comunicación. La FPGA lo procesa y orquesta los actuadores en función de eso.
Debemos cargar el programa en la FPGA mediante [icestudio](https://github.com/FPGAwars/icestudio).

# Software
Para crear comportamientos en el robot, tenemos que enviarle el estado que queremos de la PC al robot.  
Por suerte, tenemos una librería llamada "maya.py". Esta nos abstrae de la comunicación serial y formateo de las tramas que se envían al robot y nos lo simplifica como un mensaje a rellenar (con diversos campos) y enviándolo con un método tipo "send".

Aquí se puede ver un ejemplo de código de uso de la librería:

```
import maya

if not maya.connect():
    print("Error: connection with MAYA failed!")
    exit(1)
print("Conected\n")



maya.disconnect()

```

