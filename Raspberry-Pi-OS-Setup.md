Raspberry Pi 3B+

Covers:
* Network setup
* MQTT broker installation
* Web server installation


Configure wifi access

```
$ sudo r-config
$ reboot
```

Edit `/etc/hosts` adding:
```
127.0.0.1 manawa-ora-1
```

Install Mosquitto (MQTT Broker)

```
$ sudo apt-get update
$ sudo apt-get install -y mosquitto mosquitto-clients
$ sudo systemctl enable mosquitto.service
```

To enable websocket comms edit `/etc/mosquitto/mosquitto.conf`:
```
listener 9001
protocol websocket

listener 1833
protocol mqtt
```

Install [paho-mqtt](https://pypi.org/project/paho-mqtt/):
```
$ sudo pip install paho-mqtt
```

Install nginx and configure site:
```
$ sudo apt-get install nginx
$ sudo systemctl enable nginx
$ cd /etc/nginx/sites-available
$ cp default breather
$ cd ../sites-enabled
$ ln -s ../sites-available/breather .
```
with `/etc/nginx/sites-available/breather`:




When mosquitto gets weird:
```
pi@manawa-ora-1:~ $ sudo systemctl stop mosquitto.service
pi@manawa-ora-1:~ $ sudo rm /var/lib/mosquitto/mosquitto.db
pi@manawa-ora-1:~ $ sudo systemctl start mosquitto.service
```

Watch what mosquitto broker is up to by: 
```
pi@manawa-ora-1:~ $ sudo tail -f -n 20 /var/log/mosquitto/mosquitto.log
```