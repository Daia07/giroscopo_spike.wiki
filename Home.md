Welcome to the giroscopo_spike wiki!
# _**Giróscopo**_
El **giróscopo** o **giroscopio** es un dispositivo mecánico utilizado para medir, mantener o cambiar la orientación en el espacio de algún aparato o vehículo. 
Sirve para conocer el horizonte, debido a que siempre se mantendrá en una orientación perpendicular al plano o la superficie de la tierra, lo cual permite conocer y medir la orientación de un elemento, dispositivo o vehículo respecto al espacio.

Está formado esencialmente por un cuerpo con simetría de rotación que gira alrededor del eje de dicha simetría.

![](https://upload.wikimedia.org/wikipedia/commons/c/ca/3D_Gyroscope-es.png)

# _**Giróscopo de Spike**_
## **Descripción**
Además de los sensores externos del SPIKE, el concentrador SPIKE Prime tiene varios sensores integrados. Incluyendo un acelerómetro de tres ejes y un giroscopio de tres ejes.Estos dos sensores se encuentran combinados, permitiendo determinar su orientación (Adelante, atrás, arriba, abajo, lado derecho, lado izquierdo), así como gestos (Tocar, caer libremente y agitar).

El buje puede determinar su rotación alrededor de cualquiera de sus tres ejes utilizando el sensor giroscópico. Las medidas se conocen como **cabeceo**, **balanceo** y **guiñada**. Para cada eje, el sensor giroscópico mide la velocidad de rotación en grados por segundo y realiza un seguimiento del ángulo total de rotación en grados.

![](https://community.legoeducation.com/user_content/photos/000/000/31/8fd9e4f51f35c06792ff1f3788cd5540-huge-pitch-yaw-and-roll-sketch.png)

Los ángulos de balanceo y cabeceo son cero cuando el buje descansa plano sobre la batería. Las posiciones cero para balanceo y cabeceo son independientes de la posición del buje cuando lo enciende. No hay forma de restablecer los puntos cero de cabeceo y balanceo.

No obstante, la guiñada es diferente, se la puede establecer en 0 cuando se enciende. Además de restablecerla uno mismo.

## **Función**
Puede medir ángulos, crear robots de equilibrio y explorar la tecnología que impulsa una variedad de herramientas del mundo real.

Suele, como otros sensores, sufrir un efecto llamado deriva, que es un efecto inicial que existe dentro del HUB en donde pierde la orientación, por lo que uno mismo debe realizar métodos para restablecerlo.

Esta pérdida de orientación provoca que el giroscopio no sea capaz de mantener una lectura precisa de la orientación del robot o del cambio de rotación. Como resultado, el robot puede tener dificultades para realizar movimientos precisos y mantener el equilibrio.

Puede ocurrir por varias razones, como una calibración incorrecta del giroscopio, interferencias externas o desgaste físico del Lego Spike. Si el giroscopio no está correctamente calibrado, los datos de orientación pueden ser inexactos. Las interferencias externas, como campos magnéticos o vibraciones, también pueden afectar la precisión del giroscopio. Además, si el Lego Spike ha sufrido desgaste o daño físico, puede afectar el funcionamiento del giroscopio.

## **_Posibles solucionas – Verificación_**
Los errores de inicialización del giroscopio son un problema común. Si el giroscopio no se inicializa correctamente, se obtendrá lecturas de cero constantes en sus ejes de balanceo, cabeceo y guiñada. 

Es importante colocar el Spike sobre una superficie plana y estable al encenderlo, si el giroscopio se desvía, se lo puede apagar y desconectar los sensores que estén conectados. Después de mantenerlo apagado durante unos segundos, vuelva a enchufar los sensores y no toque el robot durante 5 a 10 segundos. Esto puede reinicializar el sensor giroscópico y ayudar a corregir cualquier desviación temporal del sensor.

Si uno quiere verificar que el giroscopio se inicialice correctamente se puede hacer es un programa simple para mostrar una cara sonriente cuando uno de estos valores sea distinto de cero. De lo contrario que muestre una cara triste.
