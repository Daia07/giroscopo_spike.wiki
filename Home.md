Welcome to the giroscopo_spike wiki!
# _**Giróscopo**_
El **giróscopo** o **giroscopio** es un dispositivo mecánico utilizado para medir, mantener o cambiar la orientación en el espacio de algún aparato o vehículo. 
Sirve para conocer el horizonte, debido a que siempre se mantendrá en una orientación perpendicular al plano o la superficie de la tierra, lo cual permite conocer y medir la orientación de un elemento, dispositivo o vehículo respecto al espacio.

Está formado esencialmente por un cuerpo con simetría de rotación que gira alrededor del eje de dicha simetría.

![](https://upload.wikimedia.org/wikipedia/commons/c/ca/3D_Gyroscope-es.png)

# _**Giróscopo de Spike**_
## **Descripción**
Además de los sensores externos del SPIKE, el concentrador SPIKE Prime tiene varios sensores integrados. Incluyendo un acelerómetro de tres ejes y un giroscopio de tres ejes.Estos dos sensores se encuentran combinados, permitiendo determinar su orientación (Adelante, atrás, arriba, abajo, lado derecho, lado izquierdo), así como gestos (Tocar, caer libremente y agitar).

El buje puede determinar su rotación alrededor de cualquiera de sus tres ejes utilizando el sensor giroscópico. Las medidas se conocen como **cabeceo**, **balanceo** y **guiñada** (Yaw - Izquierda o Derecha). Para cada eje, el sensor giroscópico mide la velocidad de rotación en grados por segundo y realiza un seguimiento del ángulo total de rotación en grados.

![](https://community.legoeducation.com/user_content/photos/000/000/31/8fd9e4f51f35c06792ff1f3788cd5540-huge-pitch-yaw-and-roll-sketch.png)

Los ángulos de **balanceo ** y **cabeceo **son cero cuando el buje descansa plano sobre la batería. Las posiciones cero para balanceo y cabeceo son independientes de la posición del buje cuando lo enciende. No hay forma de restablecer los puntos cero de cabeceo y balanceo. Pues se utiliza la gravedad para determinar lo que es una lectura 0.

No obstante, la **guiñada ** es diferente, se la puede establecer en 0 cuando se enciende. Además de restablecerla uno mismo. Debido a que, a diferencia de las otras dos, no tiene una brújula que le indique el norte y el sur. El sentido de las agujas del reloj es positivo en la medición.

## **Función**
Puede medir ángulos, crear robots de equilibrio y explorar la tecnología que impulsa una variedad de herramientas del mundo real. Suele ser sensible a los cambios en la dirección y la velocidad de rotación del robot, lo que puede ser utilizado para controlar movimientos y realizar acciones específicas en respuesta a estos cambios. 

Suele, como otros sensores, sufrir un efecto llamado deriva, que es un efecto inicial que existe dentro del HUB en donde pierde la orientación, por lo que uno mismo debe realizar métodos para restablecerlo.

Esta pérdida de orientación provoca que el giroscopio no sea capaz de mantener una lectura precisa de la orientación del robot o del cambio de rotación. Como resultado, el robot puede tener dificultades para realizar movimientos precisos y mantener el equilibrio.

Puede ocurrir por varias razones, como una calibración incorrecta del giroscopio, interferencias externas o desgaste físico del Lego Spike. Si el giroscopio no está correctamente calibrado, los datos de orientación pueden ser inexactos. Las interferencias externas, como campos magnéticos o vibraciones, también pueden afectar la precisión del giroscopio. Además, si el Lego Spike ha sufrido desgaste o daño físico, puede afectar el funcionamiento del giroscopio.

## _**Sobrecalentamiento del Spike**_
Si bien el sobrecalentamiento del Lego Spike puede causar problemas en su funcionamiento, no está directamente relacionado con el giroscopio sino al rendimiento general del dispositivo, incluyendo los componentes electrónicos. 

Está diseñado para funcionar dentro de ciertos límites de temperatura. Su sobrecalentamiento puede ocurrir si se utiliza durante períodos prolongados sin descanso, si se exponen a altas temperaturas ambientales o si se obstruyen los orificios de ventilación. Cuando el Lego Spike se sobrecalienta, puede experimentar problemas como un rendimiento reducido, reinicios inesperados o incluso daños permanentes en los componentes electrónicos.

## _**Posibles problemas**_
1.	**Inicialización:** Si el giroscopio no se inicializa correctamente, se obtendrán lecturas de cero constantes en sus ejes de balanceo, cabeceo y guiñada.

2.	**Orientación del giroscopio:** Es importante asegúrese de que esté nivelado cuando prenda el Spike y se use el giroscopio. 

3.	**Calibración incorrecta:** El giroscopio puede requerir una calibración adecuada para funcionar correctamente. Si no se calibra correctamente, los datos de orientación y rotación pueden ser inexactos.

4.	**Uso del giroscopio:** Evite utilizar el giroscopio para movimientos precisos. Es más adecuado para tareas de orientación general.

5.	**Ajuste del ángulo:** Es posible que sea necesario ajustar el ángulo del giroscopio. Por lo general, el valor debe ser inferior a 90 grados.

6.	**Deja de responder de forma aleatoria:** En caso de que pase esto es posible que se deba a interferencias de otros dispositivos electrónicos.

7.	**Deriva:** Se refiere a la dificultad en mantener un ángulo exacto durante el movimiento Suele ocurrir por factores como la fricción, la precisión de los motores y la programación.

## _**Posibles solucionas**_
**Inicialización:** Para que se inicialice correctamente es importante colocar el Spike sobre una superficie plana y estable al encenderlo, si el giroscopio se desvía, se lo puede apagar y desconectar los sensores que estén conectados. Después de mantenerlo apagado durante unos segundos, vuelva a enchufar los sensores y no toque el robot durante 5 a 10 segundos. Esto puede reinicializar el sensor giroscópico y ayudar a corregir cualquier desviación temporal del sensor.

**Ajustar el ángulo de giro:** En lugar de intentar girar el robot en un ángulo exacto, se puede ajustar el ángulo de giro en el programa. Por ejemplo, ajustando el ángulo de giro en 90 grados si el robot no logra girar exactamente 180 grados.

**Usar bucles:** Al utilizar bucles en el programa para repetir movimientos o chequear condiciones, uno es capaz de ajustar el ángulo de giro en incrementos pequeños hasta que el robot gire correctamente.

## _**Verificación**_
Si uno quiere verificar que el giroscopio se inicialice correctamente se puede hacer es un programa simple para mostrar una cara sonriente cuando uno de los valores sea distinto de cero. De lo contrario que muestre una cara triste.

## _**Versiones de Lego Spike**_
No hay como tal algo que nos indique que las diferentes versiones de LEGO Spike afecten al giroscopio. Sin embargo, es posible que las diferentes versiones tengan características y especificaciones técnicas diferentes que puedan afectar el rendimiento general del robot, incluyendo el giroscopio. 
