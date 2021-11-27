# RocketLogger Software Update

> The instructions do not apply when updating from RocketLogger version 1.x!
> Follow the [upgrade instructions](https://github.com/ETHZ-TEC/RocketLogger/wiki/upgrade-v2)
> when updating from RocketLogger version 1.x to the latest version.

> For the update instructions for versions up to and including 1.1.6,
> see [Software Installation (Version 1.x)](software-installation-v1).


Occasionally, an update of the RocketLogger software is required to benefit
from bugfixes and new feature an update of the RocketLogger. There are two alternative
procedures to install the latest software.
* The recommended way is to [deploy a fresh RocketLogger system](#update-with-rocketlogger-system-flasher-image)
  and continue measurements after the installation using the device's [data SD card](software-installation#rocketlogger-data-sd-card).
* If running a modified RocketLogger system and preserving its configuration is desired,
follow the instructions on how to [update the software on-device](#on-device-software-rebuild-and-update).



## Update with RocketLogger System Flasher Image

> **Warning:** This installation procedure will erase any on-device data! This includes:
> * Operating system related configuration changes, including SSH and login configurations
> * When not using the recommended [Data SD card](software-installation#rocketlogger-data-sd-card),
>   all RocketLogger configuration and measurement data

> If preserving the system configuration is desired, it is recommended to follow the
> [on-device software update](#on-device-software-rebuild-and-update) instructions.

This is the recommended way for system update when running an unmodified
RocketLogger that was set up using a [RocketLogger system flasher image](software-installation#install-prebuilt-system-image).


> **Warning:** if not using the recommended
> [SD card for RocketLogger data](software-installation#rocketlogger-data-sd-card),
> a backup of all RocketLogger related configuration and measurement data is
> required. All data not stored on the SD card will be erased when updating the
> software using a RocketLogger system flasher image!


1. Power down the RocketLogger and remove the data SD card from the logger.
2. Using a separate SD card (*not the data SD card just removed from the logger!*)
   follow the [system installation instruction] to flash the latest software
   version to the RocketLogger.
3. Instead of setting up a new data SD card, re-insert the data SD card removed
   in step 1 and continue measuring with the same configuration used before the
   RocketLogger software update.
4. Review the considerations of a new RocketLogger installation under
   [finalize system installation](software-installation#finalize-rocketlogger-system).



## On-Device Software Rebuild and Update

This is the recommend procedure for installations with modified system configuration,
such as SSH login reconfiguration or not using the recommended
[SD card for RocketLogger data](software-installation#rocketlogger-data-sd-card)

> Consider an update using a [RocketLogger system flasher image](#update-with-rocketlogger-system-flasher-image)
> when satisfying the prerequisites, or preserving system configuration is not required.


An on-device update procedure consists of cloning RocketLogger repository,
building and installing the RocketLogger software, and deploying the updated
RocketLogger web interface.


### Clone the RocketLogger Repository

1. Log into the RocketLogger device via SSH, see also [SSH configuration](software-installation#rocketlogger-ssh-configuration)
2. Clone the RocketLogger repository using `git clone https://github.com/ETHZ-TEC/RocketLogger.git`.


### Build and Install the RocketLogger Software

3. Change to the `software/rocketlogger` subfolder within the repository
   * For more details on building and installing the RocketLogger software
     refer to the README.md within this folder 
4. Build the software using the following command sequence:
   * `meson builddir` - set up the build configuration in `builddir`
   * `cd builddir` - change to the created build directory
   * `ninja` - build all required software components and configuration
5. Install the software with elevated privileges by issuing
   `sudo meson install` within the build directory.


### Deploy the RocketLogger Web Interface

6. Change to the `software/node_server` subfolder within the repository
   * For more details on building and installing the RocketLogger software
     refer to the README.md within this folder 
7. Deploy the updated web interface by running the `install.sh` script.
   For the installation of the system package dependencies, the script will
   ask for the user password to gain the required elevated permissions.


### Finalize On-Device Software Update

8. To apply system configuration related changes and conclude the software
   update reboot the RocketLogger.
   * optionally, the cloned RockerLogger repository can be removed again
9.  Review the considerations of a new RocketLogger installation under
   [finalize system installation](software-installation#finalize-rocketlogger-system).



[readme-node-server]: https://github.com/ETHZ-TEC/RocketLogger/tree/master/software/node_server#readme
[readme-image-patching]: https://github.com/ETHZ-TEC/RocketLogger/tree/master/software/software#readme
