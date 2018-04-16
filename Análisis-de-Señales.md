## Señal captada por los infrarrojos
Los infrarrojos se encuentran a una distancia de 12cm con respecto al piso, esto con el fin de encontrarnos en la zona de mayor variación de voltaje de los mismos y así poder observar fácilmente variaciones de voltaje donde se puedan identificar, por estos picos de voltaje, a los vehículos que han pasado. Por otro lado se pueden hacer perfiles de la superficie de los vehículos que están pasando y así visualizar la silueta del mismo. 

Foto de curva de calibracion

Se puede observar en la curva, marcado con color azul, el rango de voltajes y distancias respectivas usadas para el análisis de las señales. Se presenta la pendiente mas inclinada por lo que varia en gran escala el voltaje en pequeñas distancias.

Inicialmente se muestra y analiza el caso ideal de detección, donde se ejecuta a través del potenciometro de microcontrolador, con el fin de generar fluctuaciones de voltaje altas, simulando picos de voltaje:

Fluctuación de voltaje causada por el potenciometro:
Foto

Foto de la historia de la señal en 20 segundos de ejecución:
Foto

En la imagen anterior se pueden observar las 8 fluctuaciones de voltajes realizadas con el potenciometro mostrando unas curvas casi perfectas que podemos identificar como picos causados por vehículos, para realiza un análisis de primera aproximación.

Podemos usar un histograma y así visualizar mejor donde se encuentran la mayor cantidad de muestras. La referencia en 0 es la que se encuentra con mayor cantidad de muestras, como era de esperarse. Luego se presenta con mayor cantidad de ocurrencia los valores cercanos al pico, ya que es el recorrido que realiza la señal en forma de semiarco en la parte superior y se repite en cada fluctuación de voltaje realizada. 
