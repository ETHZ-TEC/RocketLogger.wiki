RocketLogger Command Line Interface User Guide
==========================================

Basic Usage
-----------

`rocketlogger mode -[option value]`

Use `rocketlogger --help`to show this help on command line.

To print the installed program version, use `rocketlogger --version`.


Modes
-----

    sample number    Acquires number of samples.
    cont             Continuously acquires samples.
    meter            Starts RocketLogger Meter.
    status           Get status of RocketLogger.
    stop             Stops RocketLogger.
    set              Set default configuration of RocketLogger (use normal options).
                       Use 'set 0' to reset the default configuration.
    conf             Print default configuration of RocketLogger.


Options
-------

    -r rate            Acquisition rate selection.
                         Possible rates: 1, 10, 100, 1k, 2k, 4k, 8k, 16k, 32k, 64k
    -u update_rate     Data update rate selection.
                         Possible update rates: 1, 2, 5, 10 (in Hz)
    -ch ch1,ch2,...    Channel selection.
                       Possible channels ('-ch all' to enable all):
                         0: I1H         4: I2H
                         1: I1L         5: I2L
                         2: V1          6: V3
                         3: V2          7: V4
    -fhr ch1,ch2       Force high-range.
                         0: no channel, 1: I1, 2: I2
    -c                 Use calibration, if existing.
                         '-c 0' to ignore calibration.
    -f file            Stores data to specified file.
                         '-f 0' will disable file storing.
    -d                 Log digital inputs.
                         Use '-d 0' to disable digital input logging.
    -a                 Log ambient sensors, if available.
                         '-a 0' to disable ambient sensor logging.
    -g                 Data aggregation mode for low sample rates.
                        Existing modes: 'average', 'downsample'.
                         '-g 0' to disable aggregation/low sample rates.
    -format format     Select file format: csv, bin.
    -size file_size    Select max file size (k, m, g can be used).
    -C comment         Comment stored in file header. Comment is ignored
                         if file saving is disabled.
    -w                 Enable webserver plotting.
                         Use '-w 0' to disable webserver plotting.
    -s                 Set configuration as default.
    -h                 Show this help.
