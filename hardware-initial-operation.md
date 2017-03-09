Hardware Initial Operation
==========================

Once the RocketLogger is assembled, the hardware should be tested quickly. The [assembly test](#assembly-test) section serves for debugging purposes. You will need:
  * A multimeter
  * A tiny screwdriver or knife
  * [Testing only] One or two power supplies with current limiting and measuring capability 


Hardware Setup
--------------

1. Attach the RocketLogger to a (unpowered) BeagleBone
2. Make sure the SD card with the RocketLogger image is correctly inserted, and connect the power supply to the BeagleBone. 
3. The power LED should light up and stay on
4. The BeagleBone should boot normally and all the LEDs should flash after about 5 seconds
5. Ground all the voltage inputs, open the RocketLogger Meter and check that all channels report values of  < 100 mV, < 1 mA (high, medium), < 1 µA (low) respectively
6. Measure the offset voltage on TP306_1 and TP306_2, and adjust it to 0 using R317_1 and R317_2 respectively
7. Measure the digital input threshold on TP400 and ajust it to 1V for testing using R401 (Note: The RC time-constant is quite high, expect some lag)
8. Done, perform a [calibration](calibration)

Please make sure that you had a look at the [Hardware Errata](hardware-errata) to learn about known limitations of the hardware.


Assembly Test
-------------

1. Connect GND (P9 pins 1, 2 / TP413), all voltages are referenced to this connection
2. Connect 3.3 V (P9 pins 3, 4 / TP415)
    1. Current limit: 20 mA
    2. The idle current draw should be less than 10 mA (measured: 0.27 mA)
    3. The 3.3 V rail may be disconnected
3. Connect 5 V (P9 pins 7, 8 / TP412) using a lab PSU
    1. Current Limit: 1000 mA
    2. The current draw should be close to 0 mA
    3. Keep this rail connected for the remainder of the tests
4. Connect 5 V or 3.3 V to PowerEnable (P9 pin 13 / TP414)
    1. The current draw should be 5mA or 3.3mA respectively (1kΩ resistor to GND)
    2. The current draw on the 5V rail should now be: 135 mA  ± 20 mA
    3. Keep the PowerEnable connection for the remainder of the tests
5. Check all the voltage supply test points
  1. TP402: +6.8 V ± 0.3 V
  2. TP403: -6.8 V ± 0.3 V
  3. TP408: +6 V ± 0.25 V
  4. TP409: -6 V ± 0.25 V
  5. TP411: +2.5 V  ± 0.1 V
  6. TP410: -2.5 V  ± 0.1 V
  7. TP407: +5 V ± 0.15 V
  8. TP406: -5 V ± 0.15 V
6. Check the compensation test points
  1. TP404: +400 mV  ± 50 mV
  2. TP405: -400 mV  ± 50 mV
4. Disable and disconnect the power supplies
5. Continue with the [hardware setup](#hardware-setup) section
