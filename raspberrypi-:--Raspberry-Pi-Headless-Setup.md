### [How to do a Raspberry Pi headless setup](https://howtoraspberrypi.com/how-to-raspberry-pi-headless-setup/) 

### Fix ubuntu sd card read only

### Enable SSH connection

### init network & ssh

find mount 
```
$ mount | grep /dev/sd
/dev/sda1 on / type ext4 (rw,relatime,errors=remount-ro,stripe=32750,data=ordered)
/dev/sdb1 on /media/kitcharoenp/boot type vfat (rw,nosuid,nodev,relatime,uid=1000,gid=130,fmask=0022,dmask=0022,codepage=437,iocharset=iso8859-1,shortname=mixed,showexec,utf8,flush,errors=remount-ro,uhelper=udisks2)
/dev/sdb2 on /media/kitcharoenp/rootfs type ext4 (rw,nosuid,nodev,relatime,data=ordered,uhelper=udisks2)

```
You simply have to create a file named ssh in the boot partition (the file does not expect any extension).

```
touch ssh
```
### [Ethernet with Static IP Address](https://learn.sparkfun.com/tutorials/headless-raspberry-pi-setup/ethernet-with-static-ip-address)


## [Make a web frame with Raspberry Pi in 30 minutes](https://www.balena.io/blog/make-a-web-frame-with-raspberry-pi-in-30-minutes/)

###[Raspberry Pi 2 IoT: Thingspeak & DHT22 Sensor](https://www.hackster.io/adamgarbo/raspberry-pi-2-iot-thingspeak-dht22-sensor-b208f4)