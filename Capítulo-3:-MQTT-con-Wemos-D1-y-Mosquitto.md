# MQTT for ESP8266 (and Arduino)
[PubSubClient](https://github.com/knolleary/pubsubclient) is an Arduino-based MQTT client. With just a few lines of code, it is very easy to either subscribe to topics or publish new ones.

## Install MQTT for Arduino IDE
Installing PubSubClient for the Arduino IDE is easy. Either install manually from GitHub or use the Arduino Package Installer. Simple!

![PubsubInstall](https://github.com/pensactius/iot_info/blob/master/assets/PubSubLibrary_Install.PNG)

## Code Example for Arduino MQTT
__Atención__: El siguiente código no pertenece a PensActius, es una copia exacta de https://www.baldengineer.com/mqtt-tutorial.html. Únicamente se ha modificado para que encienda el _LED_BUILTIN_ que es el LED azul de la Wemos D1.

El siguiente código conecta al servidor _test.mosquitto.org_. A continuación se subscribe al topic _ledStatus_. Cuando la Wemos D1 receibe un mensaje procedente del topic _ledStatus_, reacciona y enciende o apaga el _LED_BUILTIN_.

Este código lo puedes encontrar en el fichero [[led_mosquitto.ino|https://github.com/pensactius/iot_info/tree/master/tutorial/cap03/led_mosquitto/led_mosquitto.ino]]
```C++
#include <ESP8266WiFi.h>
#include <PubSubClient.h>

// Connect to the WiFi
const char* ssid = "miSSID";        // Poner aquí la SSID de la WiFi
const char* password = "miPasswd";  // Poner aquí el passwd de la WiFi
const char* mqtt_server = "test.mosquitto.org";

WiFiClient espClient;
PubSubClient client(espClient);

void callback(char* topic, byte* payload, unsigned int length) {
  Serial.print("Message arrived [");
  Serial.print(topic);
  Serial.print("] ");
  for (int i = 0; i < length; i++) {
    char receivedChar = (char)payload[i];
    Serial.print(receivedChar);
    if (receivedChar == '0')
      // ESP8266 Huzzah outputs are "reversed"
      digitalWrite(LED_BUILTIN, HIGH);
    if (receivedChar == '1')
      digitalWrite(LED_BUILTIN, LOW);
  }
  Serial.println();
}

void reconnect() {
  // Loop until we're reconnected
  while (!client.connected()) {
    Serial.print("Attempting MQTT connection...");
    // Attempt to connect
    if (client.connect("ESP8266 Client")) {
      Serial.println("connected");
      // ... and subscribe to topic
      client.subscribe("ledStatus");
    } else {
      Serial.print("failed, rc=");
      Serial.print(client.state());
      Serial.println(" try again in 5 seconds");
      // Wait 5 seconds before retrying
      delay(5000);
    }
  }
}

void setup()
{
  Serial.begin(9600);

  client.setServer(mqtt_server, 1883);
  client.setCallback(callback);

  setup_wifi();

  pinMode(LED_BUILTIN, OUTPUT);
}

void setup_wifi() {
  delay(10);
  // We start by connecting to a WiFi network
  Serial.println();
  Serial.print("Connecting to ");
  Serial.println(ssid);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
}

void loop()
{
  if (!client.connected()) {
    reconnect();
  }
  client.loop();
}
```
El fichero [[pub_mosquitto.py|https://github.com/pensactius/iot_info/blob/master/tutorial/cap03/led_mosquitto/pub_mosquitto.py]] enciende y apaga el LED interno de la Wemos D1 10 veces mediante un bucle:

```python
#!/bin/python

import paho.mqtt.publish as publish
import time

for i in range(10):
  print("Sending 0...")
  publish.single("ledStatus", "0", hostname="test.mosquitto.org")

  time.sleep(1)

  print("Sending 1...")
  publish.single("ledStatus", "1", hostname="test.mosquitto.org")

  time.sleep(1)
```

En el siguiente capítulo veremos qué cambios hacer para utilizar el broker __CloudMQTT__ con la instancia _tutorial_ que creamos en el capítulo anterior.