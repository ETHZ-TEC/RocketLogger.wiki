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
| Comment ||| Comment Length x 1B | Char Array |
| Channels | Channel Unit || Integer |
|  | Channel Scale || 4B | Integer |
|  | Data Size || 2B | 4B | Unsigned Integer |
|  | Valid Data Link || 2B | Unsigned Integer |
|  | Channel Name || 16x1B |Char Array |


* Binary data right aligned