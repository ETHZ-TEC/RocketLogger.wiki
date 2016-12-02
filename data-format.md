RocketLogger Data Format Specification
======================

The sampled data can be stored either in CSV or in binary RLD format, which is explained below.

Overview
------------
| Section | Field | | Comment|
| ----- | ----- | ----- | ----- |
| Header | Lead-In | Property 1 | General measurement information, fixed size |
| |  | ... | |
| |  | Property n | |
| | Comment | | Additional comment, variable size|
| | Channels | Channel 1 | Information about sampled channels, variable number of channels |
| | | ... | |
| | | Channel n | |
| Data | Data Block 1 | | Time stamps and channel values |
| | ... | | |
| | Data Block n | | |

File Header
------------
### Lead-In

| Field |  | Size | Type |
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
|  | Nanoseconds| 8B | Unsigned Integer |
| Comment Length || 4B | Unsigned Integer |
| Binary Channel Count || 2B | Unsigned Integer |
| Analog Channel Count || 2B | Unsigned Integer |

### Channels
| Field | Size | Type |
| ----- | ----- | ----- | 
| Channel Unit | 4B | Integer |
| Channel Scale | 4B | Integer |
| Data Size | 2B |Unsigned Integer |
| Valid Data Link | 2B | Unsigned Integer |
|  Channel Name | 16x1B |Char Array |

Data
-------


**[TBD]**

* Binary data right aligned
* Little-Endian