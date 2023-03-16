|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|Command|0x07|Yes||
|1|Flags|0x00 Use Internal<br/>0x01 Remote Temp|Yes|
|2|?|?|?|Unclear, could be temperature table value?
|3|Remote Temp||Yes|Temperature calculated as `(temp-in-C * 2) + 128`|