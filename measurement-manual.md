Typical Application
===================

![Typical Application](figures/typical_application.png)


Important Considerations
------------------------

* The LO (outer conductor) terminal of both current channels are shorted together and to the internal ground of the RocketLogger. The resistance between both terminals is < 3mΩ and not protected against overload. If the BeagleBone is connected to mains earth, these connectors will be as well.
* The HI (inner conductor) terminals of the current channels are virtually connected to the grounds. These inputs are fused with a 046702.5NR 2.5A fuse.
* The voltage inputs (inner conductor) have an extremely high input impedance, but only as long as the inputs stay within ±6V of the ground.
* The voltage guards (outer conductor) are connected to the output of the buffer amplifier. Don't connect anything to these, and don't short them together. 
* Only use probes and cables where both the innner and the outer conductor are isolated.


Measurement Recommendations
---------------------------

* Only connect one current LO port to the same potential to avoid ground loops.
  * Note that the ground of the RocketLogger is connected to the Ethernet shield, which may be connected to mains earth. Disconnect/isolate the Ethernet connection, if necessary.
* Use low resistance cables for high current measurements.
* Use a battery or an isolated power supply to reduce the effect of 50Hz noise.
* Use a sampling rate of at most 16kSPS for the best ADC performance.
* Digital interfaces and other measurement equipment can draw significant currents. Disconnect them if necessary.
* For input voltages outside the allowed voltage range, the voltage channels have a (differential) input resistance of 10kΩ.
* Try to keep the area of any loops formed by the probes as small as possible. Even small, unshielded segments can result in noticable interference, usually from the 50 Hz grid frequency.
* Keep RF transmitters away from the RocketLogger and its probes, whenever possible. WiFi dongles should be connected over an USB cable and kept at least ~ 40 cm away from the logger.
* When large currents are flowing through the RocketLogger current probes, you should use one voltage probe to measure the voltage drop across the ground connection and subtract it from the voltage mesaurements to get more precise readings.
* Note that the crosstalk between the current channels can sometimes be significant, when measuring very high and very low currents at the same time.


Troubleshooting
---------------

#### The circuit under test behaves differently when the RocketLogger is attached

Even though the range switching on the RocketLogger is very fast, it's still possible that it affects the CUT. You can force the RocketLogger into the high current range to see if the range switching is the cause of the problem. The DC burden voltage may also cause some problems, especially if high resistance probes are used.


#### There is a large ammount of 50 Hz / 100 Hz / 150 Hz interference on the signal

Due to the low noise floor of the RocketLogger, even a small pickup of interference is noticeable. The pickup is commonly caused by ground loops (see Measurement Recommendations) or 'antenna leads'. The best way to avoid second kind of inteference, is to shield the entire circuit. For this purpose, the current probes of the RocketLogger are shielded and the voltage probes are guarded, but the CUT also has to be shielded. If complete shielding of the circuit is not possible, you can use twisted cables and try to keep the loop areas as small as possible.


#### Other Issues

Refer to ["Keithley: Low Level Measurements Handbook"](http://www.tek.com/document/handbook/low-level-measurements-handbook) for additional information on precision measurements.


Input Structure
---------------

#### Current Channel Diagram

![Current Channel Diagram](figures/current_channel_diagram_min.png)


#### Voltage Channel Diagram

![Voltage Channel Diagram](figures/voltage_channel_diagram_min.png)
