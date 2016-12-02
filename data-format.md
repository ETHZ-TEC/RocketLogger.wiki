RocketLogger Data Format Specification
======================

File Header
---------------

| Section | Field |  | Size | Type |
| ----- | ----- | ----- | ----- | ----- |
| Lead-In | Magic Number || 4B | Unsigned Integer |
|  | File Version || 2B | Unsigned Integer |
|  | Header Length || 2B | Unsigned Integer |
|  | Data Block Size || 4B | Unsigned Integer |
|  | Data Block Count || 4B | Unsigned Integer |
|  | Sample Count || 8B | Unsigned Integer |
|  | Sampling Rate || 2B | Unsigned Integer |
|  | MAC Address || 6x1B | Unsigned Integer |
|  | Start Time | Seconds | 8B | Unsigned Integer |
|  |  | Nanoseconds| 8B | Unsigned Integer |
|  | Comment Length || 4B | Unsigned Integer |
|  | Binary Channel Count || 2B | Unsigned Integer |
|  | Analog Channel Count || 2B | Unsigned Integer |
| Comment |
| Channels |


* Binary data right aligned