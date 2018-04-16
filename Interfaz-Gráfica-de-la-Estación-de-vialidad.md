# Contenido:

* [Código de la Interfaz Gráfica](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Python%20Code/ITS/Interfaz%20main/Interfaz_serial.py)

* [Modo Manual](#modo-manual)

* [Modo Automático](#modo-automático)

# Estación de observación de la intercepción:
La interfaz tiene como fin que el funcionario encargado de la estación de vialidad tenga los datos pertinentes para realizar un estudio de trafico de la intercepción y poder interceder en algún momento de emergencia sobre ella si es necesario.

Cuenta con la seguridad de cubrir con todos los casos posibles de manipulación humana por lo que es imposible colocar los dos semáforos en verde tanto en modo automático como por el encargado de la estación, ya que pudiera ocasionar un accidente, pero si es posible colocar los dos semáforos en rojo para parar totalmente el trafico en caso de haber algún problema en el medio de la intercepción.

## Modo manual
Este es el modo que provee la interfaz al encargado de la estación para poder interceder en los semáforos en algún momento dado. El objetivo de esto es poder habilitar el canal si algún ente de prioridad (ambulancia, bomberos, policía etc..) lo requiere.

Luego de efectuar este procedimiento, el encargado deberá volver a colocar el modo automático para que el trafico funcione correctamente.

**Estado Neutro**
![](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Imagenes_Proyecto/Interfaz/Modo%20manual/ON/Estado%20Neutro/neutro.png)

**Estado de Apagado de ambos semáforos**
![](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Imagenes_Proyecto/Interfaz/Modo%20manual/ON/Estado%2000/edo00.png)

**Estado de Semaforo 1 prendido y Semaforo 2 apagado**
![](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Imagenes_Proyecto/Interfaz/Modo%20manual/ON/Estado%2001/edo01.png)

**Estado de Semaforo 1 apagado y Semaforo 2 prendido**
![](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Imagenes_Proyecto/Interfaz/Modo%20manual/ON/Estado%2010/s1_on_s2_off.png)

**Estado de trancision 01**
![](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Imagenes_Proyecto/Interfaz/Modo%20manual/ON/Estado%20T01/edoT01.png)

**Estado de trancision 10**
![](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Imagenes_Proyecto/Interfaz/Modo%20manual/ON/Estado%20T10/edoT10.png)

Link: vídeo de modo manual funcionando con semáforo en la maqueta

## Modo automático

Aquí están algunos de los casos representados en el modo automático, tanto en la maqueta como en la interfaz.

![](https://github.com/ejimenezb/Intelligent-Traffic-Light-Control-System./blob/master/Imagenes_Proyecto/Interfaz/Modo%20automatico/edo10auto.png)

Link: vídeo de modo automatico funcionando con semáforo en la maqueta

Regresar a [Contenido](#contenido)
