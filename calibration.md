Rocketlogger Calibration Information
===============================

Requirements
------------------
* One Keithley 2450 SMU
* Two SMU probe cables
* RocketLogger test leads

Process
-------

1.  Reset Calibration (web)
2.  Data acquisition
	* General SMU settings:
		* Two wire measurement
		* Voltages:
			* Source Voltage and Measure Voltage
			* Voltage Range: Auto
		* Currents:
			* Source Current and Measure Voltage
			* Voltage Range: 2 V (fixed)
			* Current Range: Auto
	* Sweep settings (Menu -> Source -> Sweep)
		* Type:                Linear Dual
		* Definition:     Step
		* Source ranging:  Best Fixed (to avoid SMU peaks)
		* Source delay:        250 ms
		* Once all the settings have been input (see also below), press generate, go to home and press trigger to start the sweep
	* Channels:
		* Voltages (all V channels at same time):
			* Select all V channels
			* Sweep: -5 V -> 5 V -> -5 V
			* Step: 100 mV
		* Currents (both I channels separate):
			* Source Limit: 2V
			* High:
				* Sweep: -100‌ mA -> 100 mA -> -100mA    (higher than 100mA does not work because of SMU range switching)
				* Step: 2mA
				* Force High Range
			* Medium:
				* Sweep: -35 mA -> +35 mA -> -35 mA
				* Step: 700 µA
				* Force High Range
			* Low:
				* Sweep: -1 mA -> 1 mA -> -1 mA
				* Step: 20 µA
3.  Calibration
	* Matlab (see rl_do_cal.m)
		* `[scales, offsets] = rl_calibrate( v, i1l, i1m, i1h, i2l, i2m, i2h);`
		* Copy calibration.dat to /etc/rocketlogger on the BeagleBone

Hints
-----
* Before triggering the sweep, SMU output has to be on (to avoid noise on the measurement). There should also be a step between the initial measurement and the first calibration level -> set the SMU output to 0 before triggering.
	* Alternatively you can start a sweep and then push the ON/OFF button twice to stop at another level.
* Arguments of rl_calibrate have to be whole value matrices (outputs of rl_plot) and not only a vector.
* Pay attention that there is no peak/step on the sweep data besides the wanted steps. Else, matlab will recognize this as the first sweep step!