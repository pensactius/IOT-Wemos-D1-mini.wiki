# MQTT Dashboards
Hasta ahora hemos usado programación en Python para interactuar con los dispositivos mediante mensajes MQTT. Pero lo ideal es poder usar una interfaz gráfica on-line o, mejor aún, desde el móvil. Es lo que comúnmente se conoce como _MQTT Dashboards_.

## MQTT Dash
El primer _MQTT Dashboard_ que veremos es [[MQTT Dash|https://play.google.com/store/apps/details?id=net.routix.mqttdash]]. (parece que únicamente hay versión para Android). Crearemos un botón para encender y apagar el LED de la Wemos D1 desde el móvil utilizando el servidor de test de _Mosquitto_ [[test.mosquitto.org|http://test.mosquitto.org]]. 

* El primer paso, evidentemente, es instalar la aplicación __MQTT Dash__ en nuestro móvil Android desde Google Play.
* Cargamos el programa [[led_mosquitto.ino|https://github.com/pensactius/iot_info/blob/master/tutorial/cap03/led_mosquitto/led_mosquitto.ino]] a la placa Wemos D1.
* Desde el móvil abrimos la aplicación MQTT Dash
[[Imagen|]]
* Pulsamos (+) para añadir una nueva conexión al broker de _Mosquitto_
* Como usamos el servidor _test.mosquitto.org_ únicamente es necesario poner el nombre (name) con el que identificaremos este servidor y la dirección (address). El puerto por defecto es el 1883 que ya es correcto.

![](https://github.com/pensactius/iot_info/blob/master/assets/Screenshot_2018-04-02-14-06-19.png)

* Pulsamos en el boton del disco (arriba a la derecha) para guardar los datos del broker
* Pulsamos en el nombre del servidor que acabamos de configurar para abrir el panel de controles que ahora está vacío.

![](https://github.com/pensactius/iot_info/blob/master/assets/Screenshot_2018-04-02-14-00-44.png)

* Pulsamos (+) para añadir un _widget_, en este caso será del tipo _Switch/button_. Este tipo de elemento es ideal para botones e interruptores que alternan entre estado _apagado_ y _encendido_

![](https://github.com/pensactius/iot_info/blob/master/assets/Screenshot_2018-04-02-14-01-00.png)

* En _Name_ introducimos un nombre que nos sirva para identificar el iterruptor, por ejemplo __LED__ ya que su función será encender y apagar el LED de la Wemos D1.
* En _Topic (sub)_ introducimos _ledStatus_. ¿Por qué _ledStatus_? Porque precisamente este es el topic al que la Wemos D1 se ha _subscrito_ para encender y apagar el LED. Recordemos cómo se hacía esto en el código Arduino:
```C++
...
Serial.print("Attempting MQTT connection...");
 // Attempt to connect
 if (client.connect("ESP8266 Client")) {
  Serial.println("connected");
  // ... and subscribe to topic
  client.subscribe("ledStatus");
...
```
![](https://github.com/pensactius/iot_info/blob/master/assets/Screenshot_2018-04-02-14-01-29.png)

* Más abajo podemos definir qué valores enviamos como mensaje en el estado encendido (On) y apagado (Off). Por defecto está a 1 y 0 respectivamente que es precisamente lo que el programa Arduino espera recibir.

![](https://github.com/pensactius/iot_info/blob/master/assets/Screenshot_2018-04-02-14-01-35.png)

* A continuación podemos cambiar también los iconos y el color del botón para los dos estados. Por defecto el botón es un _checkmark_ o casilla de verificación. Si pulsamos sobre esta podemos cambiar el icono. Nosotros hemos optado por un icono en forma de bombilla iluminada. Un _bug_ que he encontrado en el programa es que al cambiar el icono de uno de los estados, la selección del icono del otro estado no se mantiene. La única forma de resolver esto ha sido escogiendo el icono de uno de los estados, guardar los cambios, abrir otra vez el _widget_ para editarlo y cambiar el icono del otro estado. Usando estos pasos he podido cambiar los iconos de los dos estados:

![](https://github.com/pensactius/iot_info/blob/master/assets/Screenshot_2018-04-02-14-50-48.png)

* Para cambiar el color es el mismo procedimiento: pulsando el los cuadrados de color se puede seleccionar el color para cada uno de los estados. Hemos optado por usar un amarillo claro para el estado encendido y un gris oscuro para el estado apagado.

* Con estos cambios podemos guardar los cambios (el icono del disco arriba a la derecha)

Si lo hemos hecho todo bien tendremos una bonita interfaz de una bombilla que al pulsarla encenderá y apagará el LED de la Wemos D1. Lo más impresionante, y la razón de ser del IOT, es que podemos controlar el LED con el móvil desde cualquier lugar del planeta (siempre y cuando haya conexión a Internet, claro).