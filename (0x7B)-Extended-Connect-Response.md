A response to an extended connect request, as sent in a [[(0x5B) Extended Connect Request]] packet. Appears to be used to identify information about the unit that the thermostat is connected to.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
| 0|CommandType|0xC9||
| 1-6|TBD|0x03||
| 7-15|Unit Capabilities|(See below)||

|Byte|Bitmask|Purpose|
|----|-------|-------|
|7|0x02|Heat Disabled (if true)|
|7|0x10|Fan Byte A|
|7|0x20|Vane support|
|7|0x40|Vane swing support|
|8|0x01|Dry function disabled (if true)|
|8|0x02|Fan function disabled (if true)|
|8|0x04|Has extended temperature range|
|8|0x08|Fan Byte B|
|8|0x10|Automatic Fan Speed support|
|8|0x20|Installer Settings (Function) support|
|8|0x40|Test Mode support|
|8|0x80|Supports dry temperature|
|9|0x01|Has status display|
|9|0x02|Fan Byte C

Supported fan stages are determined through the use of the three scattered fan stage bytes. (TODO: Link code showing how to decode)

Sample Packets:

```
[FC.7B.01.30.10] C9.03.00.20.00.0A.07.05.E4.25.A6.BC.94.B8.A6.B8 2D  // Heat Pump -> ESP32 and Kumo Cloud -> MHK2
[FC.7B.01.30.10] C9.03.00.20.00.14.07.75.0C.05.A0.BE.94.BE.A0.BE A9 // MSZ-GL06NA -> mUART
```