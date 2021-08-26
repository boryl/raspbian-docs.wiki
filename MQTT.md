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

listener 9001
protocol websockets
```

https://www.eclipse.org/paho/index.php?page=clients/js/index.php

https://www.instructables.com/id/How-to-Use-MQTT-With-the-Raspberry-Pi-and-ESP8266/

https://github.com/micropython/micropython-lib/tree/master/umqtt.simple

https://boneskull.com/micropython-on-esp32-part-2/

https://randomnerdtutorials.com/micropython-mqtt-esp32-esp8266/