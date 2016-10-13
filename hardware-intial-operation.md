Hardware Initial Operation
======================

Once the RocketLogger is assembled, the hardware should be tested quickly. The [extended](#extended) section serves for debugging purposes. You will need:
  * A multimeter
  * A tiny screwdriver or knife
  * [Extended only] One/two power supplies with current measuring capability

Quick
------
1. Attach the RocketLogger to a (unpowered) BeagleBone
2. Connect the power supply to the BeagleBone
3. The power LED should light up and stay on
4. The BeagleBone should boot normally and all the LEDs should flash after about 5 seconds
5. Ground all the voltage inputs, open the RocketLogger Meter and check that all channels report values of  < 100 mV, < 1 mA (high, medium), < 1 µA (low) respectively
6. Measure the offset voltage on TP306_1 and TP306_2, and adjust it to 0 using R317_1 and R317_2 respectively
7. Measure the digital input threshold on TP400 and ajust it to 1V for testing using R401 (Note: The RC time-constant is quite high, expect some lag)
8. Done, perform a [calibration](calibration)

Extended
------------

1. Connect 5V (pins 7, 8) and 3.3V (pins 3, 4) to the P9 header with a lab PSU (testing these sequentially is also possible)
  1. Current limits: 5V -> 500 mA, 3.3V -> 100 mA
  2. The idle currents should be: 5V -> 140mA, 3.3V -> 2 mA
  3. Leave the 5V power supply connected
2. Check all the voltage supply test points
  1. TP402: +6.8 V
  2. TP403: -6.8 V
  3. TP408: +6 V
  4. TP409: -6 V
  5. TP411: +2.5 V
  6. TP410: -2.5 V
  7. TP407: +5 V
  8. TP406: -5 V
3. Check the compensation test points
  1. TP404: +400 mV
  2. TP405: -400 mV
4. Disconnect the power supplies
5. Continue with the [quick](#quick) section
