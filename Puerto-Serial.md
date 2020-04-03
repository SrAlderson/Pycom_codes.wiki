Este apartado es una solución a problema de reconocimiento del dispositivo Lopy a la hora de subir o correr un código. Cabe aclarar que este procedimiento se debe realizar cada vez que se conecte el dispositivo si se esta trabajando en una máquina virtual con sistema operativo Linux ubuntu.

Para hacer la activación del puerto serial en su maquina virtual o sistema base, basta con abrir la terminal y digitar el siguiente comando:

```python
sudo chmod 777 /dev/ttyACM0
```
Con esto se garantiza que el puerto serial quedará en funcionamiento.