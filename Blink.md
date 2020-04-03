# Código Blink

Con la estructura descrita en el archivo [documentacion lopy](https://github.com/SrAlderson/Pycom_codes) de este repositorio procederemos a digitar los siguientes códigos en cada uno de los archivos correspondientes.

### Blink.py

Este archivo se encuentra alojado dentro de la carpeta **lib** y es donde se dejara todo el código extenso. La mejor practica que se puede hacer para este archivo dejar todo denominado por funciones con el fin de dar un mejor orden y presentación al código. Además una ventaja que se vera más adelante es que al tener todo denominado por funciones solo se necesitara de hacer la exportación de la librería enunciando la función que se quiera usar.

El código que se digitara será el siguiente:

```python
import pycom 
import time

def LED():
    pycom.heartbeat(False)
    while True:
        pycom.rgbled(0xFF0000)
        time.sleep(1)
        pycom.rgbled(0x7f7f00)
        time.sleep(1)
        pycom.rgbled(0x0000FF)
        time.sleep(1)
```

Para este código se usan dos librerías: La primera *pycom* la cual permite hacer uso del led RGB que tiene incluido el dispositivo Lopy y la segunda *time* que nos permite darle un pausa al cambio de color que se quiere evidenciar. Luego se procede a crear la función que se va a llamar en el archivo main del programa, para este caso se llamará LED, después se tiene una acción propia de pycom que es *heartbeat* la cual no se habilitará ya que lo que se busca es poder ver el cambio de un color a otro.

Se procede a realizar un while true con el fin de poder tener esta función en un bucle mientras sea verdadero. Finalmente se realiza la asignación de color al led por medio del comando *rgbled()* permitiendo elegir el color que se quiera visualizar y asignandole un tiempo de espera para poder hacer el cambio.

### main.py

En el archivo principal solo se hará la importación de la librería que se vaya a implementar indicando la función que se vaya a usar, para este caso lo que se debe digitar es lo siguiente:

```python
import blink
blink.LED()
```
Lo que se hizo en este código fue primero hacer la importación de la librería creada en el apartado de arriba, para luego llamar la función que se quiera usar. 

Para poder probar el código haciendo uso de la estructura mencionada en la documentación, deberá dirigirse a la parte inferior del Visual Studio y dar click en el boton que dice *upload* con esto se garantiza que la estructura que se creo sea leída correctamente por el dispositivo.

Ya con esto solo queda programar cada uno de los nodos de acuerdo a la función que vayan a ejecutar y realizar la prueba, si todo sale bien debe quedar algo parecido a este [video]().

Nota: Si tiene problemas para que su maquina virtual o SO reconozca su dispositivo Lopy por favor haga [click aqui](https://github.com/SrAlderson/Pycom_codes/wiki/Puerto-Serial) y será redirigido a la posible solución a su problema.
