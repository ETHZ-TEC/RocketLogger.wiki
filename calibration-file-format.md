Calibration File Format
=======================

The RocketLogger calibration file is stored Little-Endian and contains the following information:

| Offset | Size (byte) | Field        | Content                                                    |
| ------ | ----------- | ------------ | ---------------------------------------------------------- |
| 0x00   | 8           | Timestamp    | Timestamp of oldest calibration data in UNIX seconds (UTC) |
| 0x08   | 4           | I1H Offset   | Offset of channel I1H in bit (integer)                     |
| 0x0C   | 4           | I1L Offset   | Offset of channel I1L in bit (integer)                     |
| 0x10   | 4           | V1 Offset    | Offset of channel V1 in bit (integer)                      |
| 0x14   | 4           | V2 Offset    | Offset of channel V2 in bit (integer)                      |
| 0x18   | 4           | I2H Offset   | Offset of channel I2H in bit (integer)                     |
| 0x1C   | 4           | I2L Offset   | Offset of channel I2L in bit (integer)                     |
| 0x20   | 4           | V3 Offset    | Offset of channel V3 in bit (integer)                      |
| 0x24   | 4           | V4 Offset    | Offset of channel V4 in bit (integer)                      |
| 0x28   | 8           | I1H Scale    | Scale of channel I1H in nA/bit (double)                    |
| 0x30   | 8           | I1L Scale    | Scale of channel I1L in 10pA/bit (double)                  |
| 0x38   | 8           | V1 Scale     | Scale of channel V1 in 10nV/bit (double)                   |
| 0x40   | 8           | V2 Scale     | Scale of channel V2 in 10nV/bit (double)                   |
| 0x48   | 8           | I2H Scale    | Scale of channel I2H in nA/bit (double)                    |
| 0x50   | 8           | I2L Scale    | Scale of channel I2L in 10pA/bit (double)                  |
| 0x58   | 8           | V3 Scale     | Scale of channel V3 in 10nV/bit (double)                   |
| 0x60   | 8           | V4 Scale     | Scale of channel V4 in 10nV/bit (double)                   |

Total size: 104 bytes


#### Calibration Measurements

When the calibration is ignored (for a recalibration run), all offsets are set to 0, all scales to 1.
