|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|Command|0x01|Yes|
|1|Flags1|Traditional hex flags|Partially|This indicates which fields are being set in this packet (see notes on bytes below)|
|2|Flags2|Traditional hex flags|Partially|
|3|Power|0x00 Off<br/>0x01 On|No|Flags1: 0x01|
|4|Mode|0x01 Heat<br/>0x02 Dry<br/>0x03 Cool<br/>0x07 Fan<br/>0x08 Auto|No|Flags1: 0x02|
|5|Target Temp Code|||Flags1: 0x04|
|6|Fan|0xFF ?||Flags1: 0x08|
|7|Vane|||Flags1: 0x10|
|8|
|9|
|10|
|11|
|12|
|13|Horizontal Vane|||Flags2:0x01|
|14|Target Temperature|||Flags1: 0x04<br/>This value is `(temp-in-degrees-C * 2) + 128` with a precision of 0.5 degrees Celcius|
|15|
