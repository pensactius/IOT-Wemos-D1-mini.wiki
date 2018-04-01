
# MQTT Brokers
A la hora de elegir un broker podemos elegir entre instalar el nuestro propio en un PC (o Raspberry/Beaglebone) o usar uno online.

## Mosquitto
[Mosquitto](http://mosquitto.org/) es un broker open source que se puede instalar localmente en un PC/Rpi/BBB. 
Si no se desea instalar localmente, existe un servidor de test en [test.mosquitto.org](http://test.mosquitto.org/) 
al que todo el mundo tiene acceso para realizar pruebas de MQTT.

_La siguiente información es un resumen de_:https://www.baldengineer.com/mqtt-tutorial.html
### Install MQTT for Python
The MQTT library I’m using is the Paho Python Client. It’s open source and supports the latest version of MQTT.

Installation is simple. First, install “pip” and then run:
```bash
pip install paho-mqtt
```
### Example MQTT Python Code for Raspberry Pi
Una vez seleccionado el broker a usar para las comuniaciones MQTT tenemos infinidad de maneras para comunicarnos con el broker. A lo largo de los capítulos veremos diferentes formas de hacerlo. Una opción sencilla es escribiendo código en Python.

Paho makes communicating with your MQTT server very simple.
```python
import paho.mqtt.publish as publish
import time
print("Sending 0...")
publish.single("ledStatus", "0", hostname="test.mosquitto.org")
time.sleep(1)
print("Sending 1...")
publish.single("ledStatus", "1", hostname="test.mosquitto.org")
```

El ejemplo anterior _publica_ en el servidor `test.mosquitto.org` el mensaje "0" o "1" bajo el _topic_ __ledStatus__.
Visualmente no se verá nada, pues únicamente se ha enviado el mensaje al servidor. Qué hacer con ese mensaje
dependerá de nosotros y las herramientas disponibles. Un ejemplo más visual sería el siguiente:

```python
import paho.mqtt.publish as publish
publish.single("temp/random", "20", hostname="test.mosquitto.org")
```
Si previamente cargamos la página http://test.mosquitto.org/gauge/ veremos cómo el _gauge_ se actualiza cada vez
que ejecutamos un _publish_ con un valor diferente.

## CloudMQTT 
Aunque CloudMQTT es una plataforma de pago, ofrece varios [[planes|https://www.cloudmqtt.com/plans.html]], entre ellos el plan _Cute Cat_ que es gratuíto.

Tras crear una cuenta en CloudMQTT (podemos utilizar las credenciales de google), nos aparece ya el panel para crear una nueva instancia:

![Panel new Instance](https://github.com/pensactius/iot_info/blob/master/assets/Panel_CloudMQTT.png)

Cada _instancia_ determina una url de servidor y los parámetros de conexión a éste, como usuario, password, etc. Veamos un ejemplo, creamos una instancia nueva con los siguientes datos:
![Datos Nueva Instancia](https://github.com/pensactius/iot_info/blob/master/assets/NuevaInstancia.png)

Tras pulsar _Create New Instance_ nos aparece en la lista de instancias:

![Lisa de Instancias](https://github.com/pensactius/iot_info/blob/master/assets/Instancias.png)

Si pulsamos ahora en la instancia podemos ver los detalles de conexión. Veremos cómo se usan en el siguiente capítulo.

![Detalles Conexion](https://github.com/pensactius/iot_info/blob/master/assets/DetalleInstancia.png)