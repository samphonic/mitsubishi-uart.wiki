A response to an extended connect request, as sent in a [[(0x5B) Extended Connect Request]] packet. Appears to be used to identify information about the unit that the thermostat is connected to.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
| 0|CommandType|0xC9||
| 1||0x03||
| 2||0x00||
| 3||0x20||
| 4||0x00||
| 5||0x0A||
| 6||0x07||
| 7||0x05||
| 8||0xE4||
| 9||0x25||
|10||0xA6||
|11||0xBC||
|12||0x94||
|13||0xB8||
|14||0xA6||
|15||0xB8||

Sample Packets:

```
[FC.7B.01.30.10] C9.03.00.20.00.0A.07.05.E4.25.A6.BC.94.B8.A6.B8 2D  // Heat Pump -> ESP32 and Kumo Cloud -> MHK2
[FC.7B.01.30.10] C9.03.00.20.00.14.07.75.0C.05.A0.BE.94.BE.A0.BE A9 // MSZ-GL06NA -> mUART
```