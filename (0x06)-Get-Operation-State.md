> **Note:** This packet's information was pulled from [SwiCago's HeatPump](https://github.com/SwiCago/HeatPump/) library. It has not been observed over the wire without specifically requesting command `0x06`.

> **Editor's Note:** This may be `GetCompressorState` instead?

This command returns diagnostic (?) information about the heat pump's operating state. This command is not used as part of normal heat pump operation.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|CommandType|0x06||
|3|CompressorFrequency|Variable|Yes|The current compressor frequency in Hertz. Not supported/reported by all units.|
|4|Operating|0x00, 0x01|Yes|A boolean indicating whether the heat pump is operating.|
