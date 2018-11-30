# Measurement Setups using the RocketLogger

This document describes three typical measurement setups using the RocketLogger and important considerations related to it. For configuration and controlling the actual measurement, checkout the [RocketLogger Measurement Control](measurement-control.md)


## Important Measurement Considerations
Carefully read and understand the following considerations to perform correct measurements and avoid damage to the RocketLogger.

**Current Channels**
- The LO terminal (outer conductor) of both current channels are shorted together and directly connected to the internal ground of the RocketLogger. The resistance between both terminals is < 3 mΩ and not protected against overload. If the RocketLogger is connected to mains earth, these connectors are as well.
- The RocketLogger's ground plane (and therefore the current LO terminals) is connected to the Ethernet shield on the BeagleBone, and may be connected to mains earth. This can result in short circuits or ground loops trough the network shield and/or the power supply when the device under test is connected to a computer or other networking device. This can be tricky and the connection can go through many devices like network switch, USB hubs, networked power supplies, etc.
- Note that the crosstalk between the current channels can sometimes be significant, when measuring very high and very low currents at the same time.

**Voltage Channels**
- The voltage channels have a single measurement connection. The measurement is referenced to internal ground (i.e. the current LO terminals) for all channels.
- The HI terminal (inner conductor) of both the current channels are virtually connected to ground. Both of these inputs are fused independently with a 046702.5NR 2.5 A fuse.
- The voltage inputs (inner conductor) have an extremely high input impedance, but only as long as the inputs stay within the measurement range of ±6 V of the ground.
- The voltage guards (outer conductor) are actively driven by the internal buffer amplifier for reduced leakage. Do not connect anything to them and do not short them together - this can damage the voltage channels.
- For input voltages outside the allowed voltage range, the voltage channels have a (differential) input resistance of 10 kΩ.

**General**
- Use probes and cables where both the inner and the outer conductor are isolated.
- Use low resistance cables for high current measurements.

- Only connect one of the current LO ports or digital GND to the same potential to avoid ground loops.
- When large currents are flowing through the RocketLogger current probes, you should use one voltage probe to measure the voltage drop across the ground connection and subtract it from the voltage measurements to get more precise readings. This can also be achieved by keeping the reference GND (current LO side) directly connected to the device begin measured, but is not always possible.
- Use a sampling rate of at most 16 kSPS for the best ADC performance.
- Digital interfaces and other measurement equipment can draw significant currents. Disconnect them if necessary.
- Try to keep the area of any loops formed by the probes as small as possible. Even small, unshielded segments can result in noticeable interference, usually from the 50 Hz grid frequency.
- Keep RF transmitters away from the RocketLogger and its probes, whenever possible. WiFi dongles should be connected over an USB cable and kept at least ~40 cm away from the RocketLogger.


---

UPDATE IN PROGRESS

---
## Typical Measurement Setup


### Single Channel Measurement

The power measurement of a single consumer is straight forward. The current LO connection (internal ground reference) of the current channel is connected on the consumer side: for high-side measurements to the supply of the circuit (VCC), for the recommended low-side measurement to the circuit ground (GND). The HI connection is connected to the GND or supply voltage of the power supply.
The single ended voltage input is connected to the other supply connection to measure the circuits exact voltage supply.

![Single channel power measurement](figures/typical_application.png)

In post processing the (merged) current and voltage channels are multiplied component wise to calculate the circuit's power consumption. For the low-side setup the sign of the current needs to be inverted, while the sign for the high-side measurement is correct.




### Parallel Measurement of Independent Subsystems

For parallel measurements the single circuit measurement is repeated on both current channels. However, the HI connection are attached to the circuit under measurements...


If both circuits have their own, isolated supply

![Parallel power measurement](figures/typical_application.png)


### Combined Measurement of Connected Subsystems

![Combined power measurement](figures/typical_application.png)



## Troubleshooting your Measurement Setup

We document a few typical issues related to the measurement setup and how the can be fixed or reduced.

1. *The circuit under measurement behaves differently when the RocketLogger is attached*

   Even though the range switching on the RocketLogger is very fast, it's still possible that it affects the circuit under measurement. You can force the RocketLogger into the high current range to see if the range switching is the cause of the problem. The DC burden voltage may also cause some problems, especially if high resistance probes are used.

2. *There is a large amount of 50 Hz / 100 Hz / 150 Hz interference on the signal*

   Due to the low noise floor of the RocketLogger, even a small pickup of interference is noticeable. The pickup is commonly caused by ground loops (see [Measurement Recommendations](#important-measurement-considerations)) or 'antenna leads'. The best way to avoid the later type of interference, is shielding the entire measurement setup. For this purpose, the current probes of the RocketLogger are shielded and the voltage probes guarded. However, the circuit under measurement has to be shielded as well. If complete shielding of the circuit is not possible, you can use twisted cables and try to keep the loop areas as small as possible.

For other issues regarding the measurement setup, we refer you to the freely available ["Keithley: Low Level Measurements Handbook"](http://www.tek.com/document/handbook/low-level-measurements-handbook) with additional information on precision measurements.


## Measurement Channel Input Structure

**Simplified Current Channel Diagram**

![Current Channel Diagram](figures/current_channel_diagram_min.png)

**Simplified Voltage Channel Diagram**

![Voltage Channel Diagram](figures/voltage_channel_diagram_min.png)

For more detailed circuit info we refer you to the [design data](design-data).
