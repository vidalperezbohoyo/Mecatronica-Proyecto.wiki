En esta página de la wiki iremos subiendo todo acerca del desarrollo del proyecto, complicaciones, ideas, cambios, pruebas…

### Primeras ideas del diseño del robot

#### Mecanismo de salto

El mecanismo del salto debe permitir almacenar una energía y liberarla de golpe para poder elevar el robot unos centímetros. Para ello se nos ha ocurrido usar un par de muelles. 
Funciona de la siguiente manera: el engranaje mellado hace avanzar al engranaje cremallera comprimiendo así el muelle. Cuando se pierda el agarre en la zona sin dientes del engranaje, liberará el muelle de golpe. El engranaje mellado puede girar siempre en el mismo sentido repitiendo este comportamiento continuamente.
![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/4d8fb42b9ff5bd126931c8bbf6a18e3818214040/imagenes/mecanismoBoceto.jpeg)

#### Ruedas

Las ruedas tienen radios con forma helicoidal para aportar flexibilidad. El grosor de la rueda será fino para disminuir el peso. Además se recubrirán de caucho o goma eva para aportar mayor agarre y amortiguación. La idea de todas las partes de este robot será minimizar el peso al máximo para permitir una mayor altura en el salto.

![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/main/imagenes/wheel.jpeg?raw=true)

### Prototipo de mecanismo de salto
Para este prototipo usamos:
- 2x Muelles fuertes
- 2x Tubo de aluminio de 8mm
- 2x Bridas
- 4x Tornillos M3 15mm 
- 4x Tuercas M3
- 2x Almohadillas antideslizantes
- Servomotor de 360º MG995
- Piezas impresas en 3D

Diseño CAD:

Resultado:
![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/98d0e26fc6f4a4cb5d102d0f0b314b669d7f48d3/imagenes/mecanismo1.JPEG)
![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/98d0e26fc6f4a4cb5d102d0f0b314b669d7f48d3/imagenes/mecanismoGif.gif)

Observaciones:
Si comprimimos el muelle y lo liberamos rápido, el sistema salta en torno a 50cm ya que es ligero al haber usado aluminio.  
En cuanto le ponemos peso el salto apenas es de 8cm.  
Comprimir los muelles requiere de mucha fuerza. ¿Será capaz el motor de darla?
El aluminio desliza bien en los agujeros de la pieza debido a que tienen una tolerancia de 0.2mm

Ahora vamos a colocarle el piñón al motor y vamos a montar un prototipo en madera para comprobar si el motor puede.  
![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/c0f7ea6893505958f454e4faba84947be5498a3d/imagenes/montajemecanismo1.JPEG)
Lo que probamos es que el mecanismo es funcional al 100% pero el robot es inviable. 
- El mecanismo es muy bruto: tiene una compresión en la que todas las piezas sufren tracción y una liberación de la energía del muelle  
muy rápida de manera que el golpe contra la mesa es bestial. Esto hace que las piezas acabasen partiéndose al tiempo.

- Toda la fuerza de compresión recae sobre la palanca que realiza el piñón sobre el engranaje cremallera haciendo que después de  
probarlo un rato, el engranaje cremallera partiera.
![](https://github.com/vidalperezbohoyo/Mecatronica-Proyecto/blob/98d0e26fc6f4a4cb5d102d0f0b314b669d7f48d3/imagenes/mecanismo%20da%C3%B1ado.jpg)

- El motor sufre mucho: estamos usando un servo 360 con engranajes metálicos y tiene la fuerza justa para funcionar. El motor prácticamente se bloquea. Esto eleva mucho el consumo en A y acabaría quemándose. Esto usando un segundo par de muelles más blandos que los primeros (los primeros imposibles de comprimir con este motor).

- El peso: un factor determinante en un robot que salta. Un motor mas potente => más metal, batería más grande y driver más grande => más peso. 

Por esto, consideramos que este proyecto no es factible para nosotros. Por ello vamos a comenzar otro nuevo. Para esto sirven los prototipos, para poder probar el concepto y ver si realmente es viable o no.