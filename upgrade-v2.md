# RocketLogger Upgrade Version 1.x to 2.0.x

Due to major changes to both the base Debian operating system as well as
the RocketLogger software infrastructure, there is no direct update option
from RocketLogger version 1.x to version 2.0.x. The RocketLogger software
version 2.0.x has to be installed from scratch. However, device-specific
configuration such as calibration data can be migrated with minimal effort,
therefore not requiring time-consuming recalibration of the device after
installing the new software release.


## Step 1: Backup

All data on the RocketLogger device or the SD card used for the installation 
will be erased irrecoverably when upgrading to the new software.
Make sure to back up any measurement data and to extract the RocketLogger
calibration data from the system folder. The relevant files and folders are
listed below. Instead of copying from a running RocketLogger, e.g. by using `ssh`,
you can also mount the SD card on any Linux operating system and copy the files
and folders relative to the file system mount point.

* `/etc/rocketlogger/` - backup the calibration data to your local machine
  (`calibration.dat` and optionally `calibration.log` files)
* `/var/www/data/` - backup any relevant `*.rld` and `*.csv` measurement data
  file from the default data location of measurements triggered via the web
  interface
* `/home/rocketlogger/` - when performing measurements using the command line
  utility via SSH, you might also have stored `*.rld` and `*.csv` measurement
  data files in the user directory or any subfolder.


## Step 2: Install new Software

With all relevant data backed up, proceed to installing the new RocketLogger
software as described in [Software Installation](software-installation).
When having backed up existing calibration data in the previous step, continue
with step 3 below before preparing a new RocketLogger Data SD card.


## Step 3: Convert Calibration

Various optimizations of the RocketLogger software required backward incompatible
changes to the calibration data format. This requires manual conversion of
existing calibration files that were generated and used for RocketLogger
version 1.x. For this purpose, the source distribution of the RocketLogger Python
Support Library includes the `convert_calibration.py` script. Alternatively the script
can be directly obtained from the repository ([convert_calibration.py](https://github.com/ETHZ-TEC/RocketLogger/blob/master/script/python/convert_calibration.py)).

Download and install the [Python package](https://pypi.org/project/rocketlogger/) as
described in the latest [Python package documentation](python) to get the relevant
package dependencies. Once installed, you can convert the existing calibration data using:
```bash
python convert_calibration.py calibration.dat
```
The script updates the calibration data format of `calibration.dat` in place
and creates a backup of the old calibration data to `calibration.dat_v1`.

Finalize the software installation by creating a RocketLogger Data SD card as
described in [Software Installation](software-installation#rocketlogger-data-sd-card)
and copy the converted `calibration.dat` file to the `rocketlogger/config`
folder on the newly created SD card.
