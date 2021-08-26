`sudo apt-get install mosquitto -y`
`sudo apt-get install mosquitto-clients -y`

`sudo nano /etc/mosquitto/mosquitto.conf`

`sudo nano /etc/mosquitto/mosquitto.conf`

At the bottom of this file, you should see the line:

`include_dir /etc/mosquitto/conf.d`

Delete this line. Add the following lines to the bottom of the file.

```
allow_anonymous false
listener 1883
protocol mqtt
listener 9001
protocol websockets
```

Python example

`pip3 install paho-mqtt`

```
import paho.mqtt.client as mqtt

# MQTT callbacks
def on_connect(client, userdata, flags, rc):
    # rc is the error code returned when connecting to the broker
    print("Connected!", str(rc))

    # Subscribe to status topic
    client.subscribe(mqtt_topic, qos=1)


def on_disconnect(client, userdata, rc):
    print("Client Got Disconnected")


def on_message(client, userdata, msg):
    msg.payload = msg.payload.decode()
    print("Topic: ", msg.topic + "\nMessage: " + msg.payload)

def send_a_message(self, message):
        self.send_msg(self.mqtt_pub_topic, message, qos=1)


def send_msg(topic, msg, qos=1):
        try:
            self.client.publish(topic, msg, qos=qos)
        except Exception as e:
            print(e)

    def on_message_status(client, userdata, msg):
        msg.payload = msg.payload.decode()
        try:
            status = int(msg.payload)
        except Exception:
            print("not valid status message")
            status = None

        print("Topic: ", msg.topic + "\nMessage: " + msg.payload)

# MQTT SETTINGS
mqtt_topic = "status"
mqtt_broker_ip = "localhost"
mqtt_port = 1883

client = mqtt.Client()

client.on_connect = on_connect
client.on_message = on_message
client.on_disconnect = on_disconnect

# Callback for specific topic
client.message_callback_add(mqtt_topic, on_message_status)

client.connect(mqtt_broker_ip, mqtt_port)
client.loop_start()
```

https://www.eclipse.org/paho/index.php?page=clients/js/index.php

https://www.instructables.com/id/How-to-Use-MQTT-With-the-Raspberry-Pi-and-ESP8266/

https://github.com/micropython/micropython-lib/tree/master/umqtt.simple

https://boneskull.com/micropython-on-esp32-part-2/

https://randomnerdtutorials.com/micropython-mqtt-esp32-esp8266/