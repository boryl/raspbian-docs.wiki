```
sudo su
echo "deb http://apt.pilight.org/ stable main" > /etc/apt/sources.list.d/pilight.list
echo "deb http://apt.pilight.org/ nightly main" >> /etc/apt/sources.list.d/pilight.list
wget -O - http://apt.pilight.org/pilight.key | apt-key add -
apt-get update
apt-get install pilight
```

/etc/pilight/config.json

```"gpio-platform": "raspberrypizero"```

```
"hardware": {
		"433gpio": {
			"sender": 0,
			"receiver": 1
		}
	},
```
Terminal:

```sudo iptables -A INPUT -s 127.0.0.1 -j ACCEPT```

/etc/network/interfaces

```
auto lo
iface lo inet loopback
allow-hotplug eth0
auto eth0
iface eth0 inet static
```


https://zsiti.eu/433mhz-rf-remote-control-on-raspberry-pi/

https://manual.pilight.org/installation.html

https://github.com/DavidLP/pilight

`sudo pilight-receive --filter=nexa_switch`

`sudo pilight-send -p nexa_switch -i 26489538 -u 0 -t`