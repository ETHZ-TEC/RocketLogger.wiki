RocketLogger Data Format Specification
======================

Data File
-----------
The sampled data can be stored either in CSV or in binary RLD format, which is explained below.

### Overview

A RLD file consists of a file header and a data structure. The data ist saved in Little-Endian.

![Data Format](figures/data_format.png)

| Section | Field | |
| ----- | ----- | ----- |
| Header | Lead-In | |
| | Comment | |
| | Channels | Channel 1 |
| | | ... |
| | | Channel n |
| Data | Data Block 1 | |
| | ... | |
| | Data Block n | |

### File Header

#### Lead-In

The file header lead in contains general measurement information and has a fixed size.

| Offset | Size (byte) | Field | Type ***Inhalt*** |
| ----- | ----- | ----- | ----- |
| Magic Number || 4B | Unsigned Integer |
| File Version || 2B | Unsigned Integer |
| Header Length || 2B | Unsigned Integer |
| Data Block Size || 4B | Unsigned Integer |
| Data Block Count || 4B | Unsigned Integer |
| Sample Count || 8B | Unsigned Integer |
| Sampling Rate || 2B | Unsigned Integer |
| MAC Address || 6x1B | Unsigned Integer |
| Start Time | Seconds | 8B | Unsigned Integer |
|  | Nanoseconds| 8B | Unsigned Integer -> move to Inhalt| 
| Comment Length || 4B | Unsigned Integer |
| Binary Channel Count || 2B | Unsigned Integer |
| Analog Channel Count || 2B | Unsigned Integer |

#### Comment

An additional comment can be put here in ASCII format. Its size is defined in the header Lead-In.

#### Channels

This part contains detailed information about all sampled channels. The channel order determines the channel position in the data block.

| Field | Size | Type | Comment |
| ----- | ----- | ----- | ----- |
| Channel Unit | 4B | Integer | **[TBD]** |
| Channel Scale | 4B | Integer | Channel scaling in power of tens (for analog channels) |
| Data Size | 2B |Unsigned Integer | Data size in block |
| Valid Data Link | 2B | Unsigned Integer | Link to additional range valid information (binary channel) |
|  Channel Name | 16x1B |Char Array | |

### Data

Every data block contains a time stamp in UNIX format (UTC) and multiple samples. The binary channels are merged to one value, right aligned with the first channel at LSB.

| Data Block | | | Size | Type |
| ----- | ----- | ----- | ----- | ----- |
| Block 1 | Time Stamp | Seconds | 8B | Integer |
| | | Nanoseconds| 8B | Integer |
| | Sample 1 | Binary Channels | 4B | Binary |
| | | Channel A<sub>1</sub> | Variable | Integer |
| | | ... | | |
| | | Channel A<sub>n</sub> | Variable | Integer |
| | ... | | | |
| | Sample n | Binary Channels |  4B | Binary |
| | | Channel A<sub>1</sub> | Variable | Integer |
| | | ... | | |
| | | Channel A<sub>n</sub> | Variable | Integer |
| ... | | | | |
| Block n | Time Stamp | Seconds | 8B | Integer |
| | | Nanoseconds| 8B | Integer |
| | Sample 1 | Binary Channels | 4B | Binary |
| | | Channel A<sub>1</sub> | Variable | Integer |
| | | ... | | |
| | | Channel A<sub>n</sub> | Variable | Integer |
| | ... | | | |
| | Sample n | Binary Channels | 4B | Binary |
| | | Channel A<sub>1</sub> | Variable | Integer |
| | | ... | | |
| | | Channel A<sub>n</sub> | Variable | Integer |


***move to separate page***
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