This packet appears to be a generic "set" command to the HVAC unit and is used to apply a new state. Conceptually, this packet can be seen as an HTTP `POST` or `PUT` request to the HVAC unit. The response to this packet *may* be a [[(0x61) Set Response]] packet.

The first byte of this packet is the command type, which is used as a disambiguator.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|CommandType|Multiple|Partial|
|1-15|Packet Specific|N/A|N/A|The exact contents of these bytes depend on the command type|

## Type 0x01 - Set Settings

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

## Type 0x07 - Set Remote Temperature

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|Command|0x07|Yes||
|1|Flags|0x00 Use Internal<br/>0x01 Remote Temp|Yes|
|2|Remote Temperature|?|?|May not be set if extended temperature is present.
|3|Extended Remote Temperature||Yes|Temperature calculated as `(temp-in-C * 2) + 128`|

When decoding this value, use byte 3 if it's non-zero. Otherwise, use byte 2. For sending, it appears to be safe to send just byte 3, but this may cause issues with older units.

## Type 0xA6 - Unknown Packet

Sent from the MHK2 to a Kumo Cloud unit, captured via logic analyzer.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|?|0xA6|No||
|1||1C
|2||00
|3||00
|4||00
|5||34
|6||00
|7||01
|8||00
|9||00
|10||00
|11||00
|12||00
|13||00
|14||00
|15||00

Sample Packets:
```
[FC.41.01.30.10] A6.1C.00.00.00.34.00.01.00.00.00.00.00.00.00.00 [87]  // captured twice with logic analyzer 
```

## Type A7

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

With a Kumo Cloud unit attached, the MHK2 was sent a [[(0x61) Set Response]] packet in return, with `ResponseCode = 0x00`.

## Type A8 

Sent from the MHK2 to a Kumo Cloud unit, captured via logic analyzer.

Sample Packets:
```
[FC 41 01 30 10] A8 01 1C DD 51 E0 00 00 00 00 00 00 00 00 00 00 [AB]
[FC 41 01 30 10] A8 01 1C DD 51 EA 00 00 00 00 00 00 00 00 00 00 [A1]
[FC 41 01 30 10] A8 01 1C DD 51 F3 00 00 00 00 00 00 00 00 00 00 [98]
[FC 41 01 30 10] A8 18 00 00 00 00 00 00 AD B3 00 00 00 00 00 00 [5E]  // ???????
[FC 41 01 30 10] A8 01 1C DD 52 06 00 00 00 00 00 00 00 00 00 00 [84]
[FC 41 01 30 10] A8 01 1C DD 52 11 00 00 00 00 00 00 00 00 00 00 [79]
[FC 41 01 30 10] A8 01 1C DD 52 19 00 00 00 00 00 00 00 00 00 00 [71]
[FC 41 01 30 10] A8 01 1C DD 52 23 00 00 00 00 00 00 00 00 00 00 [67]
[FC 41 01 30 10] A8 01 1C DD 52 2B 00 00 00 00 00 00 00 00 00 00 [5F]
[FC 41 01 30 10] A8 01 1C DD 52 35 00 00 00 00 00 00 00 00 00 00 [55]
[FC 41 01 30 10] A8 01 1C DD 52 43 00 00 00 00 00 00 00 00 00 00 [47]
[FC 41 01 30 10] A8 01 1C DD 52 4D 00 00 00 00 00 00 00 00 00 00 [3D]
[FC 41 01 30 10] A8 01 1C DD 52 57 00 00 00 00 00 00 00 00 00 00 [33]
[FC 41 01 30 10] A8 01 1C DD 52 60 00 00 00 00 00 00 00 00 00 00 [2A]
[FC 41 01 30 10] A8 01 1C DD 52 68 00 00 00 00 00 00 00 00 00 00 [22]
```

## Type AA 

Sent from the MHK2 to a Kumo Cloud unit, captured via logic analyzer.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|?|0xAA|No||
|1||01
|2||00
|3||00
|4||00
|5||00
|6||00
|7||00
|8||00
|9||00
|10||00
|11||00
|12||00
|13||00
|14||00
|15||00

Sample Packets:
```
[FC 41 01 30 10] AA 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [D3]
```