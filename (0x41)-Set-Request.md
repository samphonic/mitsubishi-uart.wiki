This packet appears to be a generic "set" command to the HVAC unit and is used to apply a new state. Conceptually, this packet can be seen as an HTTP `POST` or `PUT` request to the HVAC unit. The response to this packet *may* be a [[(0x61) Set Response]] packet.

The first byte of this packet is the command type, which is used as a disambiguator.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|CommandType|Multiple|Partial|
|1-15|Packet Specific|N/A|N/A|The exact contents of these bytes depend on the command type|

## Type 0x01 - Set Settings

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|Command Type|0x01|Yes|
|1-2|Update Flags|Traditional hex flags|Partially|Indicates which parameters to update.|
|3|Power|0x00: Off<br/>0x01: On<br>0x02: Test Mode|No|Update flag 0x0001|
|4|Operating Mode|See below|No|Update flag 0x0002|
|5|Legacy Target Temperature|See [[Temperature Units\|Special Data Types#Temperature Units]]||Update flag 0x0004|
|6|Fan|See below||Update flag 0x0008<br/>Not all values supported for all units.|
|7|Vertical Vane|0x00: Auto<br/>0x01 - 0x05: Position X<br/>0x07: Swing||Update flag 0x0010<br>Defaults to 0x5 on air handlers (?)|
|8|
|9|
|10|
|11|Prohibit Flags|See below||Update Flag 0x0040|
|12|
|13|Horizontal Vane|0x00: Auto<br/>0x01: Full Left<br/>0x02: Left<br/>0x03: Center<br/>0x04: Right<br/>0x05: Full Right<br/>0x08: Split<br/>0x0C: Swing||Update Flag 0x0100|
|14|Target Temperature|Varies<br/>See [[Temperature Units\|Special Data Types#Temperature Units]]||Update Flag 0x0004.<br />Takes priority over legacy temperature|
|15|

Sample Packets:

```
[FC.41.01.30.10]01.07.00.01.01.00.FF.01.00.00.00.00.00.00.AE.00 C6 // dual setpoint - heat 73, cool 78, current 73
```

### Operation Modes

|Value|Name|Notes|
|-----|----|-----|
|1|Heat||
|2|Dehumidify||
|3|Cool||
|7|Fan||
|8|Auto|Chooses mode based on current temp and setpoint.<br/>Reported by i-see units.|
|9|i-see Heat|Cannot be set|
|10|i-see Dry|Cannot be set|
|11|i-see Cool|Cannot be set|
|33|Auto Heat|Cannot be set, Kumo only?|
|35|Auto Cool|Cannot be set, Kumo only?|

The precise purpose for the i-see flags is currently unknown. It is *likely* safe to use `iSee` as a byte if `(mode / 0x08 == 1)`, with the actual mode as `mode % 0x08`, but this is not confirmed.

### Fan Modes

Supported fan modes can be extracted from the [[(0x7B) Extended Connect Response]] packet.

|Value|Name|
|-----|----|
|0|Auto|
|1|Quiet|
|2|Low|
|3|Medium|
|5|High|
|6|Very High|

### Prohibit Flags

Appear to lock out certain settings on the MHK?

|Bit|Purpose|Supported by mUART|Notes|
|---|-------|------------------|-----|
|0x01|Lock Power|||
|0x02|Lock Operating Mode|||
|0x04|Lock Temperature|||


## Type 0x07 - Set Remote Temperature

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|Command Type|0x07|Yes||
|1|Flags|0x00 Use Internal<br/>0x01 Remote Temp|Yes|
|2|Remote Temperature|See [[Legacy Current Temperatures\|Special Data Types#Legacy Current Temperatures]]|?|
|3|Extended Remote Temperature|See [[Enhanced Temperatures\|Special Data Types#Enhanced Temperatures]]|Yes|

When decoding this value, use byte 3 if it's non-zero. Otherwise, use byte 2. For sending, it appears to be safe to send just byte 3, but this may cause issues with older units.

Sample Packets:

```
[FC 41 01 30 10] 07 01 00 AB 00 00 00 00 00 00 00 00 00 00 00 00 [CB] 
```

## Type 0x08 - Set Run Status

Seems to correlate (at least partially) with [[0x62/0x09 Get Run Status|(0x62)-Get-Response#Type 0x09 - Get Run Status]]. Name/other flags TBD.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|Command Type|0x01|Yes|
|1-2|Update Flags|Traditional hex flags|Partially|Indicates which parameters to update.|
|3|Filter Reset|0x00: No<br/>0x01: Yes|||Update flag 0x0001|

## Type 0x1F and 0x21 - Set Functions

> **:warning: EDITING THESE SETTINGS MAY CAUSE DAMAGE TO YOUR UNIT. YOU HAVE BEEN WARNED.**
>
> Consult all relevant operation manuals for valid settings and parameters before using this command type.

Sent as part of setting installer functions for the heat pump. Command `0x1F` denotes the first page of 14 functions, while command `0x21` denotes the second page. Until more information is known about the function parameters (e.g. if only functions to update need be sent), clients should take care to get active functions, modify what they wish to change, and then send this command. Likewise, clients should take care to only send packets for the relevant page for their units (e.g. do not send a set for a function normally in Page 2 as Page 1).

Settings may be retrieved via [[Get Request 0x20 and 0x22\|(0x62) Get Response#Type 0x20 and 0x22 - Get Functions]].

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|Command Type|0x1F, 0x21|No|
|1-14|Function Settings|See [[Function Settings\|Special-Data-Types#function-settings]]||New settings to apply|
|15|End Byte|0x00|||Unsure if 0x00 has a specific value here|


## Type 0xA6 - Kumo Sensor Status

Sent from the MHK2/RedLink box to a Kumo Cloud unit, captured via logic analyzer. Only sent under certain conditions, unclear what those are yet.

> **NOTE:** The information about this packet is speculative at the moment and should not be used for active implementations. If you have any extra sensor hardware, please reach out or add your packets so that we can investigate further!

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|Command Type|0xA6|No||
|1|Flags?|1C|
|2-3|???|0x00||Flag 0x01 (?)
|4|???|00||Flag 0x02 (?)
|5|% Indoor Relative Humidity|0x00 to 0x64 (?)|No|Flag 0x04
|6|MHK2 Battery State (?)|0x00 to 0x04|No|Flag 0x08|
|7|Connected Sensor Flags (?)|See below||Flag 0x10
|8|???|00||Flag 0x20
|9|???|00||Flag 0x40

Sample Packets:
```
[FC.41.01.30.10] A6.1C.00.00.00.34.00.01.00.00.00.00.00.00.00.00 [87]  // captured twice with logic analyzer 
[FC.41.01.30.10] A6.1C.00.00.00.30.00.01.00.00.00.00.00.00.00.00 [8B]
```

### Battery States

| Value | Meaning  |
|-------|----------|
| 0x0   | OK       |
| 0x1   | Low      |
| 0x2   | Critical |
| 0x3   | Replace  |
| 0x4   | Unknown  |

### Device Flags

Unconfirmed, needs validation from people who have relevant hardware.

| Flag | Device  |
|------|---------|
| 0x01 | [MHK2](https://mylinkdrive.com/USA/Controls/MHK2?product&categoryName=Controls)/MHK1 (?) |
| 0x02 | Outdoor Sensor (MOS1?) |
| 0x04 | [Indoor Sensor](https://mylinkdrive.com/USA/Controls/PAC_USWHS003_TH_1)  |

## Type 0xA7 - Thermostat Hello

This packet is occasionally sent by the MHK2 thermostat, but only appears to receive a response when the Kumo Cloud is connected. When the MHK2 is attached to a Kumo Cloud, a [[(0x61) Set Response]] packet will be sent in return.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|Command ID|0xA7|No||
|1-3|Thermostat Model Number|Varies|||
|4-12|Thermostat Serial Number|Varies|||Missing the preceding `2`, same as Kumo's API
|13-15|Thermostat Firmware Version|Varies||Major/Minor/Revision|

The Model Number and Serial Number fields are packaged in six-bit fields that need to be specifically extracted. Sample code for this is as follows:

```python
def decode_serial(encoded_serial, word_size = 6):
    length = math.ceil(encoded_serial.bit_length() / word_size)
    result = ""
    
    for i in reversed(range(0, length)):
        byte = (encoded_serial >> (word_size * i)) & ((2 ** word_size) - 1)
        
        result += chr(byte) if byte > 0x1F else chr(byte + 0x40)
    
    return result
```

The serial number and version fields *may* be missing (returning all zeroes), though reasons for this are currently not well understood.

## Type 0xA8 

Sent from the MHK2 to a Kumo Cloud unit, captured via logic analyzer.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|Command Type|0xA8|No|
|1|Flags|Traditional hex flags||Determines which fields to process|
|2-5|Thermostat Time (?)|See [[Timestamps\|Special Data Types#Timestamps]]||Flag 0x01
|6|???|0x00, 0x01||Flag 0x02
|7|???|0x00, 0x01, 0x02||Flag 0x04
|8|Auto Heat Setpoint (?)|Varies||Flag 0x08<br/>Resets if invalid (?)
|9|Auto Cool Setpoint (?)|Varies||Flag 0x10<br/>Resets if invalid (?)
|10|???|0x00, 0x01||Flag 0x20
|11|???|0x00, 0x01||Flag 0x40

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

See [this page](https://github.com/Sammy1Am/mitsubishi-uart/wiki/Interesting-Packets#kumomhk2-heartbeat) for in-situ information about this packet.

## Type 0xAA 

Sent from the MHK2 to a Kumo Cloud unit, captured via logic analyzer.

|Byte|Purpose|Possible Values|Supported by mUART|Notes|
|---|---|---|---|---|
|0|Command Type|0xAA|No||
|1|???|0x00, 0x01
|2-5|???|0x00000000||Position unconfirmed 

Sample Packets:
```
[FC 41 01 30 10] AA 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [D3]
```