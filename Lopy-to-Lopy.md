# Código Lopy to Lopy

Este apartado tiene como función el hacer la explicación del envío de datos usando los dispositivos Lopy y la red de comunicación LoRa. 

Para comenzar se debe garantizar que los dispositivos Lopy que se van a utilizar cuenten con la ultima versión de firmware, con el fin de que al momento de usar LoRa no se vaya a generar ningun error. Por lo que si no se tiene conocimiento si el dispositivo cuenta con la ultima versión, lo invito a dar [click aquí](https://github.com/SrAlderson/Pycom_codes) y abra el archivo *documentación lopy* y haga esta actualización antes de seguir avanzando y de paso verifique si la conexión de la antena se encuentra en la conectada de manera correcta de tal manera que pueda funcionar a 915 MHz.

Una vez se haya realizado las actualizaciones pertinentes se procede a crear la carpeta en el escritorio, esto con el fin de crear un proyecto nuevo desde cero. Se hará la estructura mencionada en la [documentación](https://github.com/SrAlderson/Pycom_codes) y se crearan los archivos pertinentes. Para este caso el nombre de la carpeta será *communicationLoRa* , el nombre de la librería será *conectionNodes* y el archivo *main*.

### ConectionNodes

Aquí se harán las funciones para dos nodos, esto con el fin de no crear dos archivos diferentes dentro de la carpeta *lib* si no que sera una sola librería con dos funciones que se pueden importan según el nodo que se vaya a programar. Como todo se va  a manejar en un mismo archivo se dividirá el código en tres partes. La primera de ellas, las librerías que se van a implementar.

**Librerías**
```python
from network import LoRa
import pycom 
import machine
import time
import socket
```
La función de estas librerías es permitir el uso de la red LoRa y la creación de sockets, los cuales permitirán hacer la conexión entre los dos dispositivos. Además de usar librerias nativas de pycom y python para el correcto funcionamiento del dispositivo.

Se procede a realizar la función que se va a emplear en uno de los nodos, para ello se digitara el siguiente código.

```python

def node_1 ():

    pycom.heartbeat(False)

    lora = LoRa(mode=LoRa.LORA, region = LoRa.US915)
    s = socket.socket(socket.AF_LORA, socket.SOCK_RAW)
    pycom.rgbled(0x0000FF) # Led azul
    time.sleep(1)

    while True:

        # Envio de datos
        s.setblocking(True)
        s.send('Hola')
        pycom.rgbled(0x00FF00) # Lez verde
        print ("Mensaje enviado")
        time.sleep(1)

        # Recibe datos
        s.setblocking(False)
        data = s.recv(1024)
        pycom.rgbled(0xFF0000) # Led rojo
        print (data)
        time.sleep(1)
        time.sleep(machine.rng() & 0x0F)
```
Esta función se realiza de la siguiente manera primero se crea la variable *lora* la cual permite usar la red LoRa en donde se configura la región donde se va a usar, para el caso de Colombia la frecuencia que se tiene permitido usar es la de 915 MHz. Después se crea el socket el cual permitira hacer la conexión de los dos dispositivos, por ultimo se tiene que encender el led en azul para poder hacer la confirmación de que estos parámetros ya fueron cargados.

Dentro del while true se van a dejar los bloques que permitirán hacer la escucha y el envío de datos, esto con el fin de poder confirmar que ambos nodos estan transmitiendo y recibiendo un mensaje. Para la parte de envío se tiene que mientras esto sea verdadero se emitira un *hola*, se vera en consola el mensaje de *mensaje enviado* y el dispositivo se prenderá el led en verde.

Para la recepción de datos se tiene que mientras *setblocking* es falso se tomará el dato enviado y se guardara en una variable, para luego ser visualizada en consola y visualizada en el dispositivo con el color rojo. 

Ahora para el nodo 2 lo único que se va a cambiar será el mensaje que se va a enviar, por lo que ahora se emitirá la palabra *IoT* y cuando lo haga el color del led cambiara a amarillo. El código del nodo 2 es el siguiente:

´´´python

def node_2 ():

    pycom.heartbeat(False)

    lora = LoRa(mode=LoRa.LORA, region = LoRa.US915)
    s = socket.socket(socket.AF_LORA, socket.SOCK_RAW)
    pycom.rgbled(0x0000FF) # Led azul
    time.sleep(1)

    while True:

        # Envio de datos
        s.setblocking(True)
        s.send('IoT')
        pycom.rgbled(0x7f7f00) # Led amarillo
        print ("Mensaje enviado")
        time.sleep(1)

        # Recibe datos
        s.setblocking(False)
        data = s.recv(1024)
        pycom.rgbled(0xFF0000) # Led rojo
        print (data)
        time.sleep(1)

        time.sleep(machine.rng() & 0x0F)
```

### main.py

Aquí se dejará la exportación de las librerías y funciones necesarias para el funcionamiento del programa. Este archivo va a variar para cada uno de los nodos, por lo que se quitará el comentado de acuerdo al nodo que se vaya a programar, que dando el código de la siguiente manera.

```python

import conectionNodes
#conectionNodes.node_1()
conectionNodes.node_2()
```
Ya con esto solo queda programar cada uno de los nodos de acuerdo a la función que vayan a ejecutar y realizar la prueba, si todo sale bien debe quedar algo parecido a este [video]().
