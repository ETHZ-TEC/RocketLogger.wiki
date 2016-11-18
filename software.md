RocketLogger Software Installation Guide
==================================
* Download Debian 7.9 (Wheezy) image for the Beaglebone [here](https://beagleboard.org/latest-images) and flash it on the SD card
* Install and update system components as explained on main page [todo]
* Init folder structure: `mkdir /var/www/data /var/www/log /etc/rocketlogger`
* Copy `calibration.dat` to `/etc/rocketlogger`
* Copy debian folder an run `setup_beaglebone.sh`

### Device Tree Overlay
* Copy dto folder
* `dtc -O dtb -o dto/ROCKETLOGGER-00A0.dtbo -b 0 -@ dto/ROCKETLOGGER.dts`
* `cp dto/ROCKETLOGGER-00A0.dtbo /lib/firmware`
* Load overlay at boot: `cp dto/capemgr /etc/default/capemgr`
* For new debian version: Compile and install device tree overlay: `make` and `sudo make install` [todo]


### Software
* Copy src folder
* Install software: `make` and `sudo make install`
* Reboot to apply changes


### Webserver
* Uninstall default webserver: `apt-get remove apache2`
* Uninstall beaglebone script server and tutorial hosting: `apt-get remove bonescript bone101`
* Install new webserver: `apt-get install lighttpd`
* In `/etc/lighttpd/lighttpd.conf` change lighttpd document root to `/var/www`
* Enable php in lighttpd
```
sudo lighty-enable-mod fastcgi 
sudo lighty-enable-mod fastcgi-php
sudo service lighttpd restart
```
* Copy web interface files from `code/web/` to `/var/www/rocketlogger/`
* Download external web components and set file permissions by running `setup_web.sh` script in target directory (TBD)
