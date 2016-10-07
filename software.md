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
* In `\etc\lighttpd.conf` change lighttpd document root to `/var/www`
* Enable php in lighttpd
```bash
sudo lighty-enable-mod fastcgi 
sudo lighty-enable-mod fastcgi-php
sudo service lighttpd restart
```
* Copy web interface files from `code/web/` to `/var/www/rocketlogger/`
* Download external web components and set file permissions by running `setup_web.sh` script in target directory (TBD)
