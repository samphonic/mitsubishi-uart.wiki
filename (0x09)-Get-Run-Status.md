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
|2|Preheat||The system is preheating.|
|3|Standby||The unit is in standby mode (another unit is requesting the opposite mode).|