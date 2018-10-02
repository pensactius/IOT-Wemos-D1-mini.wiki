# Primer proyecto con Blynk

Según la propia página de Blynk:

> _"Blynk is a Platform with iOS and Android apps to control Arduino, Raspberry Pi and the likes over the Internet._

> _It's a digital dashboard where you can build a graphic interface for your project by simply dragging and dropping widgets._

> _It's really simple to set everything up and you'll start tinkering in less than 5 mins."_

Blynk nos permite de forma fácil conectar dispositivos Arduino, Raspberry Pi y otras placas a través de Internet de forma fácil. También permite crear las interfaces gráficas para controlar y monitorizar dichas placas de forma fácil.

Vamos a ver a continuación como controlar el encendido/apagado de un LED desde el móvil usando Blynk.

(Información extraída de ["Blynk/Getting Started"](https://www.blynk.cc/getting-started/))

1. Descargamos la aplicación "Blynk" para android o IOS.
1. Obtener el "Auth token": 
Cada proyecto creado con Blynk está vinculado a un "token" único que identifica ese proyecto
    * Creamos una cuenta en la aplicación Blynk para móvil.
    * Creamos un proyecto nuevo, la placa (Wemos D1 en nuestro caso) y conexión (Wifi)
    * En cuanto creemos el proyecto recibiremos el _token _por **mail**
    * Abre tu mail y busca el mail con el **Auth Token**

1. Instalamos la librería Blynk
**La librería Blynk hay que instalarla manualmente. Seguimos las instrucciones :1siguientes** 