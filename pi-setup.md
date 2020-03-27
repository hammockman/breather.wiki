Raspberry Pi 3B+

Configure wifi access

```
$ sudo r-config
$ reboot
```

Install Mosquitto (MQTT Broker)

```
$ sudo apt-get update
$ sudo apt-get install -y mosquitto mosquitto-clients
$ sudo systemctl enable mosquitto.service
```

Install [paho-mqtt](https://pypi.org/project/paho-mqtt/):
```
$ sudo pip install paho-mqtt
```