Typical Application
===================
![Typical Application](figures/typical_application.png)

Important Considerations
========================
* The LO (outer conductor) terminal of both current channels are shorted together and to the internal ground of the RocketLogger. The resistance between both terminals is < 3mΩ and not protected against overload. If the BeagleBone is connected to mains earth, these connectors will be as well.
* The HI (inner conductor) terminals of the current channels are virtually connected to the grounds. These inputs are fused with a 046702.5NR 2.5A fuse.
* The voltage inputs (inner conductor) have an extremely high input impedance, but only as long as the inputs stay within ±6V of the ground.
* The voltage guards (outer conductor) are connected to the output of the buffer amplifier. Don't connect anything to these, and don't short them together. 
* Only use probes and cables where both the innner and the outer conductor are isolated.


Measurement Recommendations
===========================
* Only connect one current LO port to the same potential to avoid ground loops.
* Use low resistance cables for high current measurements.
* Use a battery or an isolated power supply to reduce the effect of 50Hz noise.
* Use a sampling rate of at most 16kSPS for the best ADC performance.
* Digital interfaces and other measurement equipment can draw significant currents. Disconnect them if necessary.
* For input voltages outside the allowed voltage range, the voltage channels have a (differential) input resistance of 10kΩ.
* Try to keep the area of any loops formed by the probes as small as possible. Even small, unshielded segments can result in noticable interference, usually from the 50 Hz grid frequency.
* Keep RF transmitters away from the RocketLogger and its probes, whenever possible. WiFi dongles should be connected over an USB cable and kept at least ~ 40 cm away from the logger.
* If you suspect a problem with the transient burden voltage, you cand force the RocketLogger into the High Range to disable the range switching.

Input Structure
===============

## Current Channel Diagram
![Current Channel Diagram](figures/current_channel_diagram_min.png)


## Voltage Channel Diagram
![Voltage Channel Diagram](figures/voltage_channel_diagram_min.png)
