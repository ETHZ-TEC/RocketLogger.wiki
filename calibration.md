Rocketlogger Calibration
========================

Requirements
------------

* The RocketLogger to calibrate, with [software installed](software) and [initial hardware tests](hardware-initial-operation) passed
* One Keithley 2450 SMU
* Two SMU probe cables
* RocketLogger test leads
* A 1k resistor for the low current measurements
* An USB power bank (5V) with 1A+ current rating to decouple SMU and DUT


Process
-------


### Calibration Measuerements

1. Power up the RocketLogger. Use the USB power bank to avoid coupling of the SMU with the RocketLogger through the power line...
2. Select the 'Calibration Measurement' option in the web interface
3. Deselect all analog and digital channels and only enable the ones required for the specific measurement
4. Capture the following sweeps with the RocketLogger: a) Voltages (V1-V4 in parallel), b) Current Low I1, c) Current Low I2, d) Current High (I1+I2 in series)
  * Configure the RocketLogger web interface and Keithley 2450 SMU as shown in the table below.
  * Set/Change the SMU settings in the order of the table. The voltage measurement settings are also applied for the current measurements if not defined otherwise.
5. Connect the channel to measure to the SMU output (Force)
  * For *Voltage Calibration* connect all voltage probes in parallel, plus the black wire of one of the current channels (ground)
  * For *Current Low Calibration* only the channel to calibrate with a 1k resistor in series (disconnect the other current channels probe)
  * For *Current High Calibration* both channels in series without shunt resistor. The red wires go each to one of the SMU's terminal.
6. Run the calibration measurement by
  * Turn on the SMU output
  * Start the measurement on the RocketLogger
  * Press the `TRIGGER` button on the SMU to run the configured sweep sequence
  * The SMU output is automatically being disable when complete, you can then stop the RocketLogger measurement
  * Move on with the next calibration measurement until you recorded all four traces

| Setting                     | *Voltage Calibration*            | *Current Low Calibration*        | *Current High Calibration*       |
| :-------------------------- | :------------------------------: | :------------------------------: | :------------------------------: |
| **RocketLogger Web Interface**                                                                                                       |
| Filename                    | update to avoid overwriting      |                                  |                                  |
| Calibration Measurement     | ON (check)                       | ON (check)                       | ON (check)                       |
| Analog Channels Enabled     | V1, V2, V3, and V4               | either I1 or I2                  | I1 and I2                        |
| Force High Range            | not relevant                     | both OFF (uncheck)               | both ON (check)                  |
| Digital Input Channels      | OFF (uncheck)                    | OFF (uncheck)                    | OFF (uncheck)                    |
| **Keithley 2450 SMU Settings**                                                                                                       |
| *Basic Settings (Menu > Source > QuickSet)*                                                                                          |
| Function (Measurement Mode) | Source Voltage - Measure Voltage | Source Current - Measure Voltage | Source Current - Measure Voltage |
| *Sweep Settings (Menu > Source > Sweep)*                                                                                             |
| Type                        | Linear Dual                                                                                            |
| Start                       | -5.0V                            | -1.0mA                           | -100mA (1A range not so great)   |
| Stop                        | +5.0V                            | +1.0mA                           | +100mA                           |
| Definition                  | Number of Points                                                                                       |
| Points                      | 101                                                                                                    |
| Source Delay                | 250ms                                                                                                  |
| Source Ranging              | Auto                                                                                                   |
| Generate                    | Generate new sweep after settings changed                                                              |
| *Measure Settings (Menu > Measure > Settings)*                                                                                       |
| Measurement Connection      | 2-wire                                                                                                 |
| Voltage Range               | Auto                             | 2V                               | 2V                               |
| Current Range               | -                                | Auto                             | Auto                             |


### Generate Calibration Data File

Download the four measured sweep measurements and run the calibration script in Matlab (see `rl_do_cal.m` Matlab script)
1. Set the correct `filename_prefix` in `rl_do_cal.m`
2. `rl_do_cal(0)` (set create_plots to `1` to plot the residuals and pareto optimal error figures) generates the calibration file from the measurements
3. Copy `calibration.dat` to `/etc/rocketlogger` on the BeagleBone (via the `/home/rocketlogger` directory)

The Matlab calibration functions and the calibration file format is documented in the wiki: [RocketLogger Matlab Scripts](matlab) and [Calibration File Format](calibration-format)


Hints
-----
* Before triggering the sweep, SMU output has to be on (to avoid noise on the measurement). There should also be a step between the initial measurement and the first calibration level -> set the SMU output to 0 before triggering.
  * Alternatively you can start a sweep and then push the ON/OFF button twice to stop at another level.
* The Matlab script tries to detect the peaks caused by the SMU's internal range switching, they should not cause any problems.


***
PREVIOUS INSTRUCTIONS BELOW (IGNORE)
***

1.  Select the 'Calibration Measurement' option in the web interface
2.  Capture the following sweeps with the RocketLogger: Voltages, Current Low 1, Current Low 2, Current High (both)
    * General SMU settings:
        * Two wire measurement
        * Voltages:
            * Source Voltage and Measure Voltage
            * Voltage Range: Auto
        * Currents:
            * Source Current and Measure Voltage
            * Voltage Range: 2 V (fixed)
            * Current Range: Auto
    * Sweep Settings (Menu -> Source -> Sweep)
        * Type:             Linear Dual
        * Definition:       Points
        * Points:           101
        * Source Ranging:   Auto
        * Source Delay:     250 ms
        * Once all the settings have been input (see also below), press generate, go to home and press trigger to start the sweep
    * Channels:
        * Voltages (all V channels at same time):
            * Select all V channels
            * Sweep: -5 V -> 5 V -> -5 V
        * Currents:
            * Source Limit: 2V
            * High (both I channels at same time):
                * Sweep: -100‌ mA -> 100 mA -> -100mA    (the 1A range of the SMU is not too great, so we don't use it)
                * Force High Range on the RocketLogger
            * Low (both I channels separate):
                * Sweep: -1 mA -> 1 mA -> -1 mA
3.  Perform the calibration in Matlab (see rl_do_cal.m)
    * Set the correct files in rl_do_cal
    * `rl_do_cal(0)` (set create_plots to `1` to plot the residuals and pareto optimal error figures) writes a calibration file
    * Copy `calibration.dat` to `/etc/rocketlogger` on the BeagleBone (via the `/home/rocketlogger` directory)
    *  [Calibration file format](calibration-format)

Hints
-----
* Before triggering the sweep, SMU output has to be on (to avoid noise on the measurement). There should also be a step between the initial measurement and the first calibration level -> set the SMU output to 0 before triggering.
    * Alternatively you can start a sweep and then push the ON/OFF button twice to stop at another level.
* The Matlab script tries to detect the weird peaks caused by the SMU ranging, they should not cause any problems.

