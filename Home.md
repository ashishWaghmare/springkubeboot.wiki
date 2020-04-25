Welcome to the springkubeboot wiki!

Two raspberry pi with inbuilt SD

Base OS build using raspbian-lite
1. Enable SSH
 All devices need ssh hence on new SD card after installing raspbian lite, please add empty "ssh" file in boot drive
1. Two Raspberry pi (without wifi inbuilt)
  Added wifi dongle comcast for wifi support. Need to add below line
```
auto wlan0
iface wlan0 inet manual
wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf 
```
1. Two raspberry pi (with wifi) and for wifi with Dongle
  
  enable ssh by putting file in boot directory
  modify /etc/wpa_supplicant/wpa_supplicant.conf
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=IN
network={
    ssid="wifi name goes here"
    psk="password goes here"
}
```
