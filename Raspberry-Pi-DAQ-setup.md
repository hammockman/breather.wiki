
```
sudo apt update
sudo apt upgrade
```

Restart...

# GPIO status

```
gpio readall
```

And to get a picture of all pins:

```pinout```

# Enable i2c

```
sudo raspi-config
```
Got to Interfacing options then enable i2c.

# Get smbus and i2ctools

```sudo apt install python3-smbus i2c-tools```

Actually they were already installed.

Check who is on the bus:

```
i2cdetect -y 1
```

# For our setup:

Address | Device
---|---
48 | GPIO shield
77 | Barometric pressure sensor

Set bus speed using ```sudo nano /boot/config.txt``` - need to modify ```dtparam=i2c_baudrate=400000``` and ```core_freq=250```

### Add second i2c bus

Edit /boot/config.txt, adding line:

```
dtoverlay=i2c-gpio,bus=4,i2c_gpio_delay_us=1,i2c_gpio_sda=24,i2c_gpio_scl=25
```

And then 

```
i2cdetect -y 4
```

should show the bus.

## GPIO shield (XC9050)



## Barometric pressure sensor (XC-3702)


## 4 ch 12v relay board

Relay | GPIO | Component
--|--|--
1 | 17 | Inspiration valve
2 | 18 | O2 valve
3 | 21 | Exhalation valve
4 | 22 | O2 sensor heater

