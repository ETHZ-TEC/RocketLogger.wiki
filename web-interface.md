Web Interface User Guide
===================

The RocketLogger web interface enables convenient remote control of the sampling. It consists of the following three parts.


Status and Control
------------------

* Start/stop a measurement
* Display information on current measurement and the device


Configuration
-------------

*  Select the configuration for a new measurement
*  Show configuration of a currently running measurement
*  Acces log and data files
*  Store/restore a default configuration
   *  The default configuration is stored on the board and can be used for offline measurements. The RocketLogger Deamon will apply this configuration, when triggered with the hardware start/stop button.
*  Configure data file split
   *  If file split is enabled and the maximum file size is reached, new files with `_p#.rld` at the end are created (see log file), counting from 1 upwards.
   *  The first file is not renamed.
   *  It is recommended (especially for long measurements) to set a maximum file size of some 100MBs, to improve the performance in Matlab.
*  Add a comment briefly summarizing your measurement (optional, but highly recommended). This comment is stored in the header of your measurement data file and will help to better identify your measurement data.


Plots
-----

* Plot of recent values in several time scales
* Can be paused without affecting the measurements


Shortcut Keys
-------------

Key   | Action
----- | -----
s     | start/stop
d     | store configuration as default
l     | load default configuration
p     | un-/pause plot update
1-3   | change plot time scale
