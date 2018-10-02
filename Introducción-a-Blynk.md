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

1. Instalamos la librería Blynk ([Descarga](https://github.com/blynkkk/blynk-library/releases/latest))

**La librería Blynk hay que instalarla manualmente. Seguimos las instrucciones siguientes** 
    * Descarga el archivo .zip correspondiente a la librería desde [este enlace](https://github.com/blynkkk/blynk-library/releases/latest)
    * Descomprime el archivo .zip. El archivo contiene varias carpetas.
    * Copia las carpetas a **la carpeta de sketches**. Para encontrar la ruta de esta carpeta, desde el editor de Arduino abre el menú: _File->Preferences_

La estructura de tu **carpeta de sketches** debería tener la siguiente estructura:

`your_sketchbook_folder/libraries/Blynk
your_sketchbook_folder/libraries/BlynkESP8266_Lib
your_sketchbook_folder/tools/BlynkUpdater
your_sketchbook_folder/tools/BlynkUsbScript
`
Observa que _**libraries**_ está en _**libraries**_ y _**tools**_ en _**tools**_. Si no tienes la carpeta _**tools**_ puedes crearla a mano.

1. Crea tu primer código Blynk 
Blynk soporta un gran número de placas y tipos de conexiones. Para facilitarnos la tarea de crear código existe un Asistente de Código Blynk **Blynk Examples Sketch Builder**
([Descarga](http://examples.blynk.cc/))