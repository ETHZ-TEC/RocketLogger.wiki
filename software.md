RocketLogger Software Installation Guide
==================================

### Device Tree Overlay
* Copy dto folder
* Compile device tree overlay: `dtc -O dtb -o ROCKETLOGGER-00A0.dtbo -b 0 -@ ROCKETLOGGER-00A0.dts`
* Copy compile overlay: `cp ROCKETLOGGER-00A0.dtbo /lib/firmware`
* Load overlay at boot: `cp capemgr /etc/default/capemgr`
* Reboot to apply changes

### Software
* Copy src folder
* Install software: `make`and `sudo make install`


