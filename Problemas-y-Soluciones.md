## **Deriva** 
El giroscopio suele, como otros sensores, sufrir un efecto llamado deriva, que es un efecto inicial que existe dentro del HUB en donde pierde la orientación o se le dificulta mantener un ángulo exacto, por lo que uno mismo debe realizar distintos métodos para restablecerlo. 

Esta pérdida de orientación provoca que el giroscopio no sea capaz de mantener una lectura precisa de la orientación del robot o del cambio de rotación. Como resultado, el robot puede tener dificultades para realizar movimientos precisos o mantener el equilibrio.

Puede ocurrir por varias razones, como una calibración incorrecta del giroscopio, interferencias externas o desgaste físico del Lego Spike. Si el giroscopio no está correctamente calibrado, los datos de orientación pueden ser inexactos. Las interferencias externas, como campos magnéticos o vibraciones, también pueden afectar la precisión del giroscopio. Además, si el Lego Spike ha sufrido desgaste o daño físico, puede afectar el funcionamiento del giroscopio. Otro factor suele ser la fricción, la precisión de los motores y la programación.

## **Inicialización** 
Si el giroscopio no se inicializa correctamente, se obtendrán lecturas de cero constantes en sus ejes de balanceo, cabeceo y guiñada. 

Para que se inicialice correctamente es importante colocar el Spike sobre una superficie plana y estable al encenderlo. Si el giroscopio se desvía, se puede apagar el HUB y desconectar los sensores que estén conectados. Después de mantenerlo apagado durante unos segundos, vuelva a enchufar los sensores y no toque el robot durante 5 a 10 segundos. Esto puede reinicializar el sensor giroscópico y ayudar a corregir cualquier desviación temporal del sensor.

## **Calibración incorrecta** 
El giroscopio requiere una calibración adecuada para funcionar correctamente. Si no se calibra correctamente, los datos de orientación y rotación pueden ser inexactos. Por lo que hay que tener en cuenta que esto puede afectar la precisión de las mediciones del giroscopio y, por lo tanto, afectar el rendimiento y la funcionalidad del robot.

## **Ajuste del ángulo** 
Cuando tenemos un valor incorrecto del ángulo es necesario **ajustarlo** de forma específica para que funcione correctamente. Por ejemplo, al girar un robot 180 grados, el ángulo debe ser inferior a los 180 grados. Así para cada grado al que uno quiera llegar.

Otro medio posible para ajustar el ángulo es usar **bucles**, al utilizarlos en el programa para repetir movimientos o chequear condiciones, uno es capaz de ajustar el ángulo de giro en incrementos pequeños hasta que el robot gire correctamente.

Otro problema puede ser la **deriva** del ángulo en donde existe la posibilidad de que el ángulo del giroscopio tenga lecturas que pueden cambiar incluso cuando el giroscopio está inmóvil. Para evitar esto, es importante asegurarse de que el HUB esté completamente inmóvil mientras es conectado y durante el arranque.

## **Sobrecalentamiento**
Si bien el sobrecalentamiento del Lego Spike puede causar problemas en su funcionamiento, no está directamente relacionado con el giroscopio sino al rendimiento general del dispositivo, incluyendo los componentes electrónicos. 

Está diseñado para funcionar dentro de ciertos límites de temperatura. Su sobrecalentamiento puede ocurrir si se utiliza durante períodos prolongados sin descanso, si se exponen a altas temperaturas ambientales o si se obstruyen los orificios de ventilación. Cuando se sobrecalienta, puede experimentar problemas como un rendimiento reducido, reinicios inesperados o incluso daños permanentes en los componentes electrónicos.

## **Versiones de Lego Spike**
No hay como tal algo que nos indique que las diferentes versiones de LEGO Spike afecten al giroscopio. Sin embargo, es posible que las diferentes versiones tengan características y especificaciones diferentes que puedan afectar el rendimiento general del robot, incluyendo el giroscopio. 