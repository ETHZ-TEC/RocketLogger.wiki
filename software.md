RocketLogger Software Installation Guide
==================================
* Download Debian 7.9 (Wheezy) image for the Beaglebone [here](https://beagleboard.org/latest-images) and flash it on the SD card
* Install and update system components as explained on main page [TBD]
* Copy debian folder and run `setup_beaglebone.sh`
* Copy `calibration.dat` to `/etc/rocketlogger` [TBD]

### Device Tree Overlay
* Copy dto folder
* `dtc -O dtb -o dto/ROCKETLOGGER-00A0.dtbo -b 0 -@ dto/ROCKETLOGGER.dts`
* `cp dto/ROCKETLOGGER-00A0.dtbo /lib/firmware`
* Load overlay at boot: `cp dto/capemgr /etc/default/capemgr`
* For new debian version: Compile and install device tree overlay: `make` and `sudo make install` [TBD]


### Software
* Copy src folder
* Install software: `make` and `sudo make install`
* Reboot to apply changes


### Webserver
* Copy webserver folder and run `setup_web.sh`
* Create password file `htpasswd -c /home/rocketlogger/.htpasswd 'username'`

# [TBD]
* Change web folder to /var/www/rocketlogger
* In `/etc/lighttpd/lighttpd.conf` change lighttpd document root to `/var/www`
* Enable php in lighttpd
```
sudo lighty-enable-mod fastcgi 
sudo lighty-enable-mod fastcgi-php
sudo service lighttpd restart
```
