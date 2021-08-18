# RocketLogger Wiki


Welcome to the RocketLogger wiki pages, your primary source of information on installing, configuring, using and extending the RocketLogger platform.

Where to start:
* To get started with a RocketLogger cape fresh from the factory, start with
  the [Initial Setup](#initial-setup).
* For setting up an already assembled RocketLogger, proceed to the second
  step, the [Software Installation](#initial-setup).
* With a fully calibrated RocketLogger device, head to [Performing Measurements](#performing-measurements) to start your first measurement.
* The post processing of RocketLogger measurements is best done using the
  feature-rich [Data Processing Support](#measurement-data-processing).


## Initial Setup

Get your RocketLogger ready for the first measurements:
1. [Hardware Initial Operation](hardware-initial-operation)
2. [RocketLogger Software Installation](software-installation)
3. [RocketLogger Calibration](calibration)

From time to time, you might want to update the software to install bugfixes and improvements.
* [Upgrade to RocketLogger Version 2.0.0](upgrade-v2)
* [Update the RocketLogger Software](software-installation#software-updates)


## Performing Measurements

To read up on how to use the RocketLogger for your measurements, you might be interested in the following:
* [Measurement Setups](measurement-setup)
* [Measurement Control](measurement-control)
  * [Command Line Interface](measurement-control#rocketlogger-command-line-interface)
  * [Web Interface](measurement-control#rocketlogger-web-interface)
  * [Hardware Button](measurement-control#hardware-startstop-button)


## Measurement Data Processing

For the analysis of RocketLogger measurements, we provide binary file import support for Python and MATLAB:
* [Python Support Documentation](https://github.com/ETHZ-TEC/RocketLogger/wiki/python) (available from the [Python Package Index](https://pypi.org/project/rocketlogger/))
* [MATLAB Support Reference](matlab) (deprecated, to be removed, see #11)

**Code Example:** For an extensive data processing example, we refer to our recent [dataset publication](https://doi.org/10.5281/zenodo.3346975). Beside sample data, it includes documented processing scripts that make use of the Python Support Library.


## Hardware

For everyone interested in the specifics of the RocketLogger hardware:
* [Initial Operation](hardware-initial-operation)
* [Design Data](hardware-design-data)
* [Datasheet](datasheet)
* [Parameter Measurement](parameter-measurement)
* [Hardware Errata](hardware-errata)
* [Hardware Improvements/Extensions](hardware-extensions)


## Software

Documentation of the RocketLogger software stack and definition of the file formats used:
* [Software Doxygen Documentation](https://github.com/ETHZ-TEC/RocketLogger/wiki/software)
* [Python Support Documentation](https://github.com/ETHZ-TEC/RocketLogger/wiki/python)
* [MATLAB Support Reference](matlab)
* [Data Format Specification](data-format)
* [Calibration File Format](calibration-file-format)
