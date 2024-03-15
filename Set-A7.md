This packet is occasionally sent by the MHK2 thermostat, but it doesn't generate a response from the heat pump.  It's possible other systems might actually respond.  The 'Possible Values' below are the only sequence I've seen, but I'll try to catalog others if they show up.  A packet type of `0x41` suggests it's trying to set a setting of some sort, but the lack of response (and amount of bytes filled in) is suspicious.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|?|0xA7|No||
|1||34
|2||82
|3||F2
|4||C3,CB
|5||5C,4E
|6||0C,4C
|7||08
|8||CC
|9||30
|10||CB,E7
|11||0E,3D
|12||32,B2
|13||01,00
|14||00,01
|15||01,00

Sample Packets:

```
[FC 41 01 30 10] A7 34 82 F2 CB 4E 4C 08 CC 30 E7 3D B2 00 00 00 [F0]
[FC 41 01 30 10] A7 34 82 F2 CB 4E 4C 08 CC 30 E7 3D B2 01 01 01 [ED]
```

With a Kumo Cloud unit attached, the MHK2 was sent a [[(0x61) Set Response]] packet in return, with `ResponseCode = 0x00`. This appears to be an ACK of receiving this packet.