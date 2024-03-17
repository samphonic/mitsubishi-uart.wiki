A response to an extended connect request, as sent in a [[(0x5B) Extended Connect Request]] packet. Appears to be used to identify information about the unit that the thermostat is connected to.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
| 0|CommandType|0xC9||
| 1-6|TBD|0x03||
| 7-15|Unit Capabilities|(See below)||

|Byte|Bitmask|Purpose|
|---|---|---|
|7|0x02|0=Has Heat, 1=No Heat|
|7|0x20|Has air direction|
|7|0x40|Supports direction swing|
|8|0x01|0=Has dry function; 1=No dry|
|8|0x02|0=Has Ventilation; 1=No Ventilation|
|8|0x04|Has extended temperature range|
|8|0x10|0=Has auto fan speed; 1=No auto|
|8|0x20|Has unit function setting|
|8|0x40|Has test run|
|8|0x80|Display setting temp of dry|
|9|0x01|Has status display|

Sample Packets:

```
[FC.7B.01.30.10] C9.03.00.20.00.0A.07.05.E4.25.A6.BC.94.B8.A6.B8 2D  // Heat Pump -> ESP32 and Kumo Cloud -> MHK2
[FC.7B.01.30.10] C9.03.00.20.00.14.07.75.0C.05.A0.BE.94.BE.A0.BE A9 // MSZ-GL06NA -> mUART
```