This packet is issued by the heat pump in response to a [[(0x42) Get Request]] packet. Unlike the ack-only form of Packet 0x61, this packet will include response information.

The first byte of this packet represents the command type that is being responded to. That is, if a device requested 0x02, the first byte of this packet will in turn be 0x02.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|CommandType|Multiple|Partial|
|1-15|Packet Specific|N/A|N/A|The exact contents of these bytes depend on the command type.|

## Type 0x02 - Get Current Settings

TODO

## Type 0x06 - Get Operation State

> **Note:** This packet's information was pulled from [SwiCago's HeatPump](https://github.com/SwiCago/HeatPump/) library. It has not been observed over the wire without specifically requesting command `0x06`.

> **Editor's Note:** This may be `GetCompressorState` instead?

This command returns diagnostic (?) information about the heat pump's operating state. This command is not used as part of normal heat pump operation.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|CommandType|0x06||
|3|CompressorFrequency|Variable|Yes|The current compressor frequency in Hertz. Not supported/reported by all units.|
|4|Operating|0x00, 0x01|Yes|A boolean indicating whether the heat pump is operating.|

## Type 0x09 - Get Run Status

> **Note:** This packet's information was pulled from [echavet's CN105](https://github.com/echavet/MitsubishiCN105ESPHome) library.


This command returns information about the heat pump's current run status. It is unclear if this is called as part of normal operaiton

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|CommandType|0x09||
|3|StatusFlags|Variable||A bitmask of flags indicating the heat pump's current status.|
|4|Stage|0x00 - 0x06||The current stage of the heat pump fan.|


### Status Flags

|Bit|Purpose|Supported by mUART|Notes|
|---|-------|------------------|-----|
|0|Filter||The filter needs to be serviced.|
|1|Defrost||The outdoor unit is in a defrost cycle.|
|2|HotAdjust||The system is preheating.|
|3|Standby||The unit is in standby mode (another unit is requesting the opposite mode).|