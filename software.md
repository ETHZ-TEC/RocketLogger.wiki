RocketLogger Software Installation Guide
==================================

* Folder structure: `mkdir /var/www/data /var/www/log /etc/rocketlogger`
* Copy `calibration.dat` to `/etc/rocketlogger`

### Device Tree Overlay
* Copy dto folder
* Compile device tree overlay: `dtc -O dtb -o ROCKETLOGGER-00A0.dtbo -b 0 -@ ROCKETLOGGER-00A0.dts`
* Copy compile overlay: `cp ROCKETLOGGER-00A0.dtbo /lib/firmware`
* Load overlay at boot: `cp capemgr /etc/default/capemgr`


### Software
* Copy src folder
* Install software: `make`and `sudo make install`
* Reboot to apply changes


### Webserver
* Uninstall default webserver: `apt remove apache2`
* Uninstall beaglebone script server and tutorial hosting: `apt remove bonescript bone101`
* Install new webserver: `apt install lighttpd`
* Copy web interface files from `code/web` to `/var/www/`
* TODO: lighttpd config
