# RocketLogger Software Installation (Version 1.x)

> For the installation of version 2.0.0 and later refer to [Software Installation](software-installation).

## System Image Setup

Start on your local computer by installing the Debian operating system on the SD card:
1. Download the latest system image of Debian 7.11 (Wheezy), i.e. the `bone-debian-7.11-lxde-4gb-armhf-2016-06-15-4gb.img.xz` image file from the [firmware release repository](https://debian.beagleboard.org/images/bone-debian-7.11-lxde-4gb-armhf-2016-06-15-4gb.img.xz), or using the `get_image.sh` bash script found in the `software/debian/` folder.
2. Flash this image onto an empty SD card following steps #0.B to #0.F of official BeagleBone [Getting Started Guide](https://beagleboard.org/getting-started) or using the `flash_image.sh <image file> <SD card target>` bash script found in the same folder.
3. Remove the SD card from your computer and insert it into the powered-down RocketLogger. Connect the power supply and network cable to boot your system.
4. Once the logger started up, login via SSH as root: `ssh root@<host>`, where `<host>` refers to the RocketLogger's IP address or hostname. **ATTENTION:** For security reasons, this login will be deactivated by the setup script.

You should now have an SSH session open in your terminal that should show `root@beaglebone:~#`. If not, login as described above. It is important that you perform the following steps inside this SSH session.

5. Install `git` and `ntp` tools first using `apt-get install git ntp`
6. Clone the RocketLogger repository using `git clone https://github.com/ETHZ-TEC/RocketLogger.git`
7. Change to the folder `software/debian/` of the cloned repository
8. Run the setup script to perform the necessary system configuration `./setup_beaglebone.sh`
9. Once completed (it takes a while) the script asks to reboot. Confirm to reboot the system to complete this one-time system configuration.

After reboot, you log into the system with the RocketLogger default configuration listed below. You will need SSH access to compile and install the RocketLogger software as described in the following sections.


#### SSH Login Info Summary

After initial system setup, you will only be able to login as `rocketlogger` user using the default SSH key. The user password is only useful for gaining root privileges once logged in (using `sudo`). Password only and root logins are blocked.
The required settings are summarized in the table below.

`<host>` refers to the RocketLogger's IP address or hostname.

| Setting        | RocketLogger config |  SSH flag |
| -------------- | ------------------- | --------- |
| SSH port       | 2322                | `-p 2322` |
| Private key    | [rocketlogger.default_rsa][rocketlogger.default_rsa] | `-i rocketlogger.default_rsa` |
| Username       | rocketlogger        | `rocketlogger@<host>` |
| User password  | beaglebone          | not used for login |


The full SSH login command for the RocketLogger configuration is:
```
ssh -p 2322 -i ~/.ssh/rocketlogger.default_rsa rocketlogger@<host>
```

After successful login, an SSH session starting with `rocketlogger@beaglebone:~$` should be opened.


> **Note:**
> _We highly recommend that you replace the standard key with an SSH key generated yourself._
> _To do so, replace both files in the `/home/rocketlogger/.ssh/` folder!_
>
> How to generate your own key is explained in the [SSH Help at GitLab](https://gitlab.com/help/ssh/README).


## RocketLogger Software Installation

Log into an SSH session as described above. Make sure you have a copy of the rocketlogger repository by cloning (or pulling the latest) the repository: `git clone https://github.com/ETHZ-TEC/RocketLogger.git`.
 

### Device Tree Overlay

1. Change to the subfolder `software/device_tree_overlay`
2. Compile and install device tree overlay: `make` and `sudo make install`


### RocketLogger Binary

1. Change to the subfolder `software/rocketlogger`
2. Build and install software: `make` and `sudo make install`
3. Reboot to apply all changes


### Webserver/Control Interface

This component is optional, but highly recommended for convenient device control.
1. Change to the subfolder `software/webserver`
2. Run `sudo ./setup_web.sh`
3. Create password file using the command `htpasswd -c /home/rocketlogger/.htpasswd "username"`. Remember the set password, you will use it later to login to the web interface.


### Calibration

Now it is time to perform a calibration of the RocketLogger. To do so follow the [Calibration Guide](calibration). If reinstalling a device with existing calibration, the calibration files can be reused.



## Software Updates

Updating the software is also straight forward. Backup any important measurement data before updating!
1. Pull the last revision of the repository
2. Rebuild and install the [RocketLogger binary](#rocketlogger-binary)
3. Run the [web interface install script](#webservercontrol-interface) to update the web interface (existing password files can be reused)
4. Reboot

Updates to the system configuration or the device tree overlay are not necessary unless otherwise noted in the [release notes](https://github.com/ETHZ-TEC/RocketLogger/blob/master/CHANGELOG.md). You might need to set a new default measurement configuration if the configuration file structure was updated. Calibration is hardware specific and recalibration not necessary when updating the software only.



[rocketlogger.default_rsa]: https://github.com/ETHZ-TEC/RocketLogger/raw/release-2.0.0/software/system/setup/user/rocketlogger.default_rsa
