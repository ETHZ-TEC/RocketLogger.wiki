RocketLogger Matlab Code
======================

Data Class (rld)
--------------

*  Read RLD file:`obj = rld(file_name, decimation_factor)`
*  Plot channels: `plot(obj, channel, absolute_time, pretty_plot)`
*  Get channel names: `names = get_channels(obj)`
*  Get channel data: `values = get_data(obj, channel)`
*  Get time of samples: `timestamps = get_time(obj, absolute_time)`
*  Merge current channels: `merged = merge_channels(obj)`

Calibration Class (rl_cal)
--------------

*  Write calibration file
*  Read values from calibration file
*  Fix calibration signs
*  Calibrate
