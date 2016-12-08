Calibration File
-----
The RocketLogger calibration file is stored Little-Endian and contains the following information:

| Field | Size | Type |
| ------- | ------- | ------- |
| Time stamp  | 8B | Unsigned Integer|
| Channel Offsets [I1H, I1L, V1, V2, I2H, I2L, V3, V4]  |  8x4B | Integer |
| Channel Scalings  [I1H, I1L, V1, V2, I2H, I2L, V3, V4]  | 8x8B | Double |

* Time stamp of oldest calibration data in UNIX time (UTC)
* Channel calibration offsets in bit
* Channel calibration scalings
    * Voltages in 10nV/bit
    * High currents in nA/bit
    * Low currents in 10pA/bit

When the calibration is ignored (for a recalibration run), offsets are set to 0, scales to 1.