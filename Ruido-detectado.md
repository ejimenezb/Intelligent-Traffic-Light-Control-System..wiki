# Contenido:

* [Código de la detección de ruido](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Python%20Code/ITS/Ruido/FFT_Ruido.py)
 
* [Ruido por mal muestreo](#ruido)
 
* [Ruido intrínseco del infrarrojo](#ruido-intrínseco-del-infrarrojo)

# Ruido presente en el infrarrojo 

## Ruido:
El primer ruido detectado fue el producido por un error de velocidades de muestreo, ya que se estaba muestreando a una velocidad de 1Khz y la velocidad máxima de muestreo del infrarrojo es de 200Hz por lo que tuvimos que aumentar el periodo de muestreo de 1ms a 10ms para poder visualizar bien la señal.

![](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Imagenes_Proyecto/Analisis%20de%20ruido/Ruido.png)

El color rojo marca el voltaje al cual llega el ruido desconocido antes de reconocer que era producido por un mal muestreo, el color naranja marca el voltaje natural del ruido intrínseco del infrarrojo y el cuadro verde marca un pico negativo ocasionado por los vidrios de los vehículos (mejor explicado en la sección de análisis de la señales).

Análisis temporal y frecuencial:
![](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Imagenes_Proyecto/Analisis%20de%20ruido/fourier%20ruido.png)

## Ruido intrínseco del infrarrojo

Análisis temporal y frecuencial:
![](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Imagenes_Proyecto/Analisis%20de%20ruido/fourier%20intrinseco.png)

Regresar a [Contenido](#contenido)
