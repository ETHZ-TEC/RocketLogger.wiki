# RocketLogger Measurement Control

The RocketLogger offers three options to control your measurements:

1. The fully featured [command line interface tool](#rocketlogger-command-line-interface)
2. A feature rich [web interface](#rocketlogger-web-interface) for convenient remote control with sample live preview
3. A [hardware button](#hardware-startstop-button) for start and stop mobile measurements or standalone measurements without any network connectivity

---


## RocketLogger Command Line Interface

The command line interface (CLI) offers control over every aspect of the measurements.

### Basic Usage

The basic CLI command structure is:
```
rocketlogger mode -[option value]
```
To print detailed usage and list of options of the CLI, use the `rocketlogger --help` command. The installed program version is printed using the `rocketlogger --version` command.

### CLI Measurement Modes

The CLI tool support the following measurement modes:
```
sample number   Acquires number of samples.
cont            Continuously acquires samples.
meter           Starts RocketLogger Meter.
status          Get status of RocketLogger.
stop            Stops RocketLogger.
set             Set default configuration of RocketLogger (use normal options).
                Use 'set 0' to reset the default configuration.
conf            Print default configuration of RocketLogger.
```

### CLI Options

The list of command line options is given below:
```
-r rate             Acquisition rate selection.
                        Possible rates: 1, 10, 100, 1k, 2k, 4k, 8k, 16k, 32k, 64k
-u update_rate      Data update rate selection.
                        Possible update rates: 1, 2, 5, 10 (in Hz)
-ch ch1,ch2,...     Channel selection.
                    Possible channels ('-ch all' to enable all):
                        0: I1H         4: I2H
                        1: I1L         5: I2L
                        2: V1          6: V3
                        3: V2          7: V4
-fhr ch1,ch2        Force high-range.
                        0: no channel, 1: I1, 2: I2
-c                  Use calibration, if existing.
                        '-c 0' to ignore calibration.
-f file             Stores data to specified file.
                        '-f 0' will disable file storing.
-d                  Log digital inputs.
                        Use '-d 0' to disable digital input logging.
-a                  Log ambient sensors, if available.
                        '-a 0' to disable ambient sensor logging.
-g                  Data aggregation mode for low sample rates.
                    Existing modes: 'average', 'downsample'.
                        '-g 0' to disable aggregation/low sample rates.
-format format      Select file format: csv, bin.
-size file_size     Select max file size (k, m, g can be used).
-C comment          Comment stored in file header. Comment is ignored
                        if file saving is disabled.
-w                  Enable webserver plotting.
                        Use '-w 0' to disable webserver plotting.
-s                  Store current configuration as default.
-h                  Show this help.
```

---


## RocketLogger Web Interface

The RocketLogger web interface enables convenient remote control of the sampling. It consists of the following three parts.

### Status and Control

* Start/stop a measurement
* Display information on current measurement and the device


### Measurement Configuration

*  Select the configuration for a new measurement
*  Show configuration of a currently running measurement
*  Access log and data files
*  Store/restore a default configuration
   *  The default configuration is stored on the board and can be used for offline measurements. The RocketLogger deamon will apply this configuration, when triggered with the hardware start/stop button.
*  Configure data file split
   *  If file split is enabled and the maximum file size is reached, new files with `_p#.rld` at the end are created (see log file), counting from 1 upwards.
   *  The first file is not renamed.
   *  It is recommended (especially for long measurements) to set a maximum file size of some 100 MB to few GB, to improve the performance in Matlab.
*  Add a comment briefly summarizing your measurement (optional, but highly recommended). This comment is stored in the header of your measurement data file and will help to better identify your measurement data.


### Measurement Preview Plots

* Plot of recent values in several time scales
* Can be paused without affecting the measurements


### Web Interface Shortcut Keys

There are a few shortcut keys integrated into the web interface for power users.

Key   | Action
:---: | :------------------------------
  S   | start/stop
  D   | store configuration as default
  L   | load default configuration
  P   | un-/pause plot update
 1-3  | change plot time scale (1: 1 s/div, 2: 10 s/div, 3:100 s/div)

---


## Hardware Start/Stop Button

The RocketLogger also features a hardware button to start and stop continuous measurements. Depending on the measurement state indicated by the status LED (off: idle, on: measurement running), a new measurement with the stored default settings is started or the currently running measurement stopped. The default configuration used for a new measurement is configurable using the command line or web interface.

The location of the hardware START/STOP button and the STATUS LED on the RocketLogger:

![RocketLogger Hardware Interface](figures/rocketlogger_hardware_interface.svg)
