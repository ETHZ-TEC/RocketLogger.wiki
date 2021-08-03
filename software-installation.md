# RocketLogger Software Installation

> For the installation instructions for versions up to and including 1.1.6, see [Software Installation (Version 1.x)](software-installation-v1).

The most straight-forward way to install the RocketLogger software stack is using the pre-built
[System Flasher Image](#install-prebuilt-system-image) that is based on the latest BeagleBone
system image. Alternatively, an official BeagleBone can be flashed onto the BeagleBone and the
RocketLogger system configuration and software installed step by step on top of it.


## Prerequisites

Before starting the software installation make sure to meet the following prerequisites:
* BeagleBone Green (recommended) or Black as host platform
* RocketLogger Cape, verified and installed on the host platform as described in
  [Hardware Initial Operation](hardware-initial-operation)
* Reasonably fast micro SD card with a minimal capacity of 2 GB for the system setup
  (UHS-I U3 card with at least 32 GB is recommended)
* 5 V, 2 A micro USB power supply
* RocketLogger case to protect your logger and for nicer user interface (optional)

The installation on top of an official BeagleBone system additionally requires:
* Internet connectivity from the RocketLogger
* Linux host computer connected to the same network as the RocketLogger to run the remote system
  configuration and installation installation scripts


## Install Prebuilt System Image

The recommended and most straight-forward way to install the RocketLogger software is flashing the
prebuilt RocketLogger system flasher image provided with every RocketLogger release (starting with
version 2.0.0).

> The scripts to independently build a RocketLogger flasher image are available in the repository
> For more instructions on this check the to the respective [README][readme-image-patching]
> in the `software/system` subfolder.

To install the RocketLogger system image follow the installation steps below that are divided into
three sections.


### Prepare the Flasher SD Card
1. Download the RocketLogger system flasher image `rocketlogger-flasher-v<version>.img.xz` from the
   [release page][], e.g. for version 2.0.0: [`rocketlogger-flasher-v2.0.0.img.xz`][image v2.0.0]
2. Optionally, verify the downloaded file by comparing its SHA-256 hash.
3. Download the system flasher image onto the SD card using one of the following two alternatives:
   * On a Linux operating systems, the image can be downloaded to the SD card using the
      [`flash_system.sh`][flash_image.sh]. The command line arguments are detailed in the comments
      section at the beginning of that script.
   * Alternatively, use the [balenaEtcher][] to download the image
      to the SD card which is available for most operating system. For detailed instructions follow
      [Steps #0.B to #0.F][beaglebone] of the official BeagleBone getting started documentation.

### Flashing the RocketLogger System
4. Insert the SD card into the (powered-down) RocketLogger.
5. Power up the RocketLogger by inserting the micro USB power supply.
   When using a BeagleBone Black (instead of Green): make sure to press the USER/BOOT button during
   startup to make sure the system boots from the SD card.
6. After the boot procedure of about 30 seconds the flashing procedure of the internal eMMC starts
   which is indicated by moving LED lights. Wait for more than 5 minutes for this process to complete
   and the RocketLogger to power down and all LEDs to turn off.
7. Unplug the micro USB power supply and remove the SD card.
   > Hint: at this point you may want use the same SD card to flash additional RocketLogger systems
   > by starting over at step 4, before proceeding to the next step.


### Finalize RocketLogger System
8. Initialize the SD card with a file system partition for storing RocketLogger configuration and
   measurement data using the [`prepare_sdcard.sh`][prepare_sdcard.sh] script. The command line
   arguments are detailed in the comments section at the beginning of that script.
   For details on the file system structure and how to set it up manually, refer to the section
   [RocketLogger Data SD Card](#rocketlogger-data-sd-card).
9. Insert the prepared RocketLogger data SD card and power up the RocketLogger to complete the
   software installation.

> Before using the RocketLogger for power measurement you should perform a calibration by following
> the instruction under [Calibration](calibration).


## Install on Clean BeagleBone Image

> :construction: _This section is still under construction!_
> 
> For now refer to the still closely related instructions under
> [Software Installation (Version 1.x)](software-installation-v1) and the final steps in section
> [Finalize RocketLogger System](#finalize-rocketlogger-system).



## RocketLogger Data SD Card

As of version 2.0.0 the RocketLogger system runs from the internal eMMC memory and the SD card is
used solely to store RocketLogger configuration files and measurement data.


### SD Card Structure

The RocketLogger system assumes an [ext3][], [ext4][] or [FAT32][] file system with the following
folder structure:
* `rocketlogger/config` - folder containing configuration data such as:
  * user calibration data
  * default measurement configuration
  * calibration measurement data
* `rocketlogger/data` - default folder used to store any measurement data files
  * the data within this folder is exposed and manageable in the web interface


### SD Card Initialization

To manually set up a RocketLogger Data SD from your favorite operating system:
1. Erase and format the SD card with an [ext3][], [ext4][] or [FAT32][] file system
2. Mount the file system and create a `rocketlogger` folder, and within the `rocketlogger` folder
   create tow additional `config` and `data` sub-folders.
3. For Linux file systems make sure to give full permissions to any user, e.g. by executing
   ```bash
   chmod -R 777 rocketlogger
   ```
   in the root folder of the SD card's file system (likely to be executed with root permissions)
4. If available copy existing RocketLogger configuration files, such as device specific
   calibration (`calibration.dat`) to `rocketlogger/config` on the SD card.

Alternatively, the [`prepare_sdcard.sh`][prepare_sdcard.sh] script may be used on Linux operating
systems to automate above steps 1-3. The command line arguments are detailed in the comments
section at the beginning of that script.


## Troubleshooting Installation

1. *The BeagleBone does not boot from SD card.*
   
   * The BeagleBone Green and Black have different boot order priorities. While the BeagleBone Green
     boots from an SD card by default, the USER button needs to be pressed on the BeagleBone Black.
   * If the system still does not boot from SD card verify that the SD card is marked as bootable
     and has a bootloader installed. Try flashing the SD card again if in doubt.
   * Remove the SD card and any power supply from the RocketLogger for 30 seconds and try again.

2. *The installation procedure does not start as described (no moving LEDs after more than 1 minute)*
   
   * Check remark above on booting from SD card.
   * Use a fast SD card (UHS-I U3 or minimum speed class 10 card recommended), otherwise the
     installation process might be significantly slowed down.



[release page]: https://github.com/ETHZ-TEC/RocketLogger/releases/
[image v2.0.0]: https://github.com/ETHZ-TEC/RocketLogger/releases/download/v2.0.0/rocketlogger-flasher-v2.0.0.img.xz
[flash_image.sh]: https://github.com/ETHZ-TEC/RocketLogger/raw/release-2.0.0/software/system/flash_image.sh
[prepare_sdcard.sh]: https://github.com/ETHZ-TEC/RocketLogger/raw/release-2.0.0/software/system/prepare_sdcard.sh
[readme-image-patching]: https://github.com/ETHZ-TEC/RocketLogger/tree/release-2.0.0/software/system#readme

[beaglebone]: https://beagleboard.org/getting-started#update
[balenaEtcher]: https://www.balena.io/etcher/
[ext3]: https://en.wikipedia.org/wiki/ext3
[ext4]: https://en.wikipedia.org/wiki/ext4
[FAT32]: https://en.wikipedia.org/wiki/File_Allocation_Table
