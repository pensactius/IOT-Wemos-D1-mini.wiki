# Primer proyecto con Blynk

Según la propia página de Blynk:

> _"Blynk is a Platform with iOS and Android apps to control Arduino, Raspberry Pi and the likes over the Internet._

> _It's a digital dashboard where you can build a graphic interface for your project by simply dragging and dropping widgets._

> _It's really simple to set everything up and you'll start tinkering in less than 5 mins."_

Blynk nos permite de forma fácil conectar dispositivos Arduino, Raspberry Pi y otras placas a través de Internet de forma fácil. También permite crear las interfaces gráficas para controlar y monitorizar dichas placas de forma fácil. Deberemos instalar una serie de aplicaciones y librerías antes de empezar:

1. Descargamos la aplicación "Blynk" para android o IOS.
1. Obtener el "Auth token": 
   Cada proyecto creado con Blynk está vinculado a un "token" único que identifica ese proyecto
     * Descargamos la aplicación para móvil [Blynk App](https://play.google.com/store/apps/details?id=cc.blynk&hl=en) . Deberemos crear una cuenta **desde la aplicación** antes de poder crear ningún proyecto.
     * Creamos un proyecto nuevo, seleccionamos la placa (**Wemos D1** en nuestro caso) y conexión (**Wifi**)
     * En cuanto creemos el proyecto recibiremos el _token _por **mail**
     * Abre tu mail y busca el mail con el **Auth Token**

1. Instalamos la librería Blynk desde Arduino usando el gestor de librerías (Programa/Incluir Libreria/Administrar Bibliotecas). Si filtramos la búsqueda con la palabra "Blynk" aparecerá el primero:

![Librería Blynk](https://github.com/pensactius/IOT-Wemos-D1-mini/blob/master/assets/BlynkLibrary.png)

## Crea tu primer código Blynk

Vamos a ver a continuación como controlar el encendido/apagado de un LED desde el móvil usando Blynk.
 
Blynk soporta un gran número de placas y tipos de conexiones. Para facilitarnos la tarea de crear código existe un asistente de código: **Blynk Examples Sketch Builder**

1. Abre el Asistente (pulsa [aquí](http://examples.blynk.cc/))

    * Escoge la placa (en este caso la Wemos D1)
    * Escoge tu conexión (WiFi, en este caso)
    * Para este ejemplo sencillo elegiremos la plantilla más básica. A la izquierda, en **Examples** escoge `GettingStarted/Blynk Blink`

1. Pega el Auth Token
    * En el código de la plantilla hay un apartado con la siguiente línea:
   ```cpp
   char auth[] = "YourAuthToken";
   ```
Puedes pegar el _token_ ahora -recuerda que lo recibes via mail- y así ya lo tendrás en el código generado. Pégalo en la sección de la izquierda,  donde pone **Auth Token (optional)**
 
   En el código generado debería quedar algo así:

```cpp
    char auth[] = "53e4da8793764b6197fc44a673ce4e21";
```
    
1. Copia el código generado a un proyecto nuevo de Arduino pulsando el botón **Copy Example**
1. Sube el código a la placa Wemos.

Ya hemos terminado la parte de programación de la Wemos. En el próximo capítulo veremos cómo crear la interfaz gráfica que controlará el encendido/apagado del LED desde el móvil.