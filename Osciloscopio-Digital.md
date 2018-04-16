# Contenido:

* [Código del Osciloscopio](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Python%20Code/ITS/OsciloscopioTimeReal.py)

* [Adquisición de señales analógicas](#adquisición-de-señales-analógicas)

* [Protocolo de comunicación](#protocolo-de-comunicación)

## Adquisición de señales analógicas 

La adquisición de señales analógicas para análisis de su comportamiento en un lenguaje de alto nivel es de gran importancia para la detección en tiempo real y registro de comportamiento de una señal bajo distintas circunstancias. Con este fin se implemento un osciloscopio digital, el cual nos proporciona toda la información necesaria de la señal que esta siendo recibida a través del serial. 

Funcionamiento del Potenciometro y el ADC en las pruebas con el osciloscopio digital:
![](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Imagenes_Proyecto/Osciloscopio%20digital/ADC.png)

Adquisición de señal sinusoidal con variación de frecuencia:
![](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Imagenes_Proyecto/Osciloscopio%20digital/Moviendo%20frec.png)

## Protocolo de comunicación

El protocolo de comunicación que se implemento entre el DEMOQE y la computadora a través del serial fue de la siguiente:

CABECERA BYTE_1 BYTE_2 BYTE_3 BYTE_4 BYTE_5 BYTE_6 BYTE_7 BYTE_8

Cada dos bytes representan un sensor analógico, donde se esta pasando información en 12 bits.
Los BYTE_1 Y BYTE_2 representa el infrarrojo del canal 1, los BYTE_3 Y BYTE_4 representa el infrarrojo del canal 2, los BYTE_5 Y BYTE_6 representan el ultrasonido del canal 1 y los BYTE_7 Y BYTE_8 representan el ultrasonido del canal 2.

* CABECERA: 
Esta esta conformada por "0xFN" donde "N" es el numero de sensores analógicos usados.

* BYTE_i Y BYTE_(i+1):
En estos dos bytes se estan enviando la data de manera generica, donde su estructura es la siguiente 

BYTE_i= "0 D1 D2 B1 B2 B3 B4 B5"
BYTE_(i+1)= "0 B6 B7 B8 B9 B10 B11 B12"

De esa forma están distribuidos los 12 bits de información. Podemos observar que el byte "BYTE_i" contiene la informacion de un par de digitales por lo que cada analógico tiene capacidad de ingresar en su trama dos bits de sensores digitales.

En nuestro caso se implementaron 4 sensores analógicos y dos sensores digitales por lo que solo usamos un par de 8 bits disponibles.

Regresar a [Contenido](#contenido)
 