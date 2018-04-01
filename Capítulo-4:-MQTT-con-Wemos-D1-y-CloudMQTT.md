En este capítulo veremos cómo conectar a una instancia creada en el broker __CloudMQTT__. 

Recordemos la instancia que habíamos creado:

![Detalles Conexion](https://github.com/pensactius/iot_info/blob/master/assets/DetalleInstancia.png)

De la imagen anterior los datos que necesitamos son los siguientes:

|Servidor|Puerto|Usuario|Password|
|--------|-------|--------|------|
|m23.cloudmqtt.com|13013|bowmxsdl|DYbXI6WWOwMe|

Necesitamos modificar el código Arduino para que se conecte a la instancia que hemos creado en este broker. El código Arduino puede encontrarse en [[led_cloudmqtt.ino|https://github.com/pensactius/iot_info/blob/master/tutorial/cap03/led_cloudmqtt/pub_cloudmqtt.py]]

No voy a poner el código entero porque es prácticamente idéntico al anterior capítulo. Pero si merece la pena destacar cómo se realiza la conexión:

```C++ {.line-numbers}
// Connect to the WiFi
const char* ssid = "WiFi_SSID";         // Poner aquí el nombre de la WiFi
const char* password = "WiFi_Password"; // Poner aquí el password de la WiFi
const char* mqtt_server = "m23.cloudmqtt.com"; // Servidor de la instancia CloudMQTT
```

La tercera línea es dónde definimos el servidor, que se corresponde con el nombre del servidor de la instancia. En este caso, además, debemos proporcionar un usuario y password:

```C++ {.line-numbers}
...
 // Attempt to connect,               <<Usuario>> << Password >>
 if (client.connect("ESP8266 Client", "bowmxsdl", "DYbXI6WWOwMe")) {
  Serial.println("connected");
...
```
Por último hay que especificar el puerto, pues no estamos usando el 1883 como en _mosquitto_:

```C++ 
...
void reconnect() {
 // Loop until we're reconnected
 while (!client.connected()) {
 Serial.print("Attempting MQTT connection...");

 // Attempt to connect,  
client.setServer(mqtt_server, 13013); 
...

```

Cargamos el código a la placa Wemos D1 y ya sólo queda ver los cambios a realizar en el código Python. El nuevo fichero se puede encontrar en el archivo [[sub_cloudmqtt.py|https://github.com/pensactius/iot_info/blob/master/tutorial/cap03/led_cloudmqtt/pub_cloudmqtt.py]]. La línea para especificar el servidor, usuario, password y el puerto es la siguiente:

```Python
...
publish.single("ledStatus", "0", hostname="m23.cloudmqtt.com", 
        auth={'username':"bowmxsdl", 'password':"DYbXI6WWOwMe"},
        port=13013)
...
...
  print("Sending 1...")
  publish.single("ledStatus", "1", hostname="m23.cloudmqtt.com",
        auth={'username':"bowmxsdl", 'password':"DYbXI6WWOwMe"},
        port=13013)
...
```

Se puede ver que para indicar el usuario y el password se especifica el parámetro _auth_ en forma de diccionario:
```Python
auth={'username':"bowmxsdl", 'password':"DYbXI6WWOwMe"},
```