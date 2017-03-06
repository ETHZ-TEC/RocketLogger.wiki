Hardware Errata
===============

Overview
--------

The following errata exist in the different hardware revision. Erratas of versions before v1.0 were not tracked here.

| Errata | Workaround |  v1.0 |
| :----- | :--------: | :---: |
| SUP-1  |     yes    |   x   |


#### SUP-1: Ground Loop in RocketLogger Cape Supply

*Problem*: Workload on the BeagleBone can generate spikes in measurements.

*Workaround*: Physically cut the following BeableBone connector headers. Please refer to the schematic, available under [Hardware Design Data](design-data).
* Header P8: cut two GND pins 01 and 02 (801 and 802 in schematic, page 2)
* Header P9: cut four GND pins 43 to 46 (943, 944, 945, and 946 in schematic, page 2)
