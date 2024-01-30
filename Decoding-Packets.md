Packets sent on Mitsubishi's CN105 port seem to follow a general structure (though depending on the device, the actual content seems to vary a bit e.g. [this project](https://github.com/m000c400/Mitsubishi-CN105-Protocol-Decode) seems to have found a lot of water-heater related commands that won't be present in this project currently).   Thanks to [m000c400/Mitsubishi-CN105-Protocol-Decode](https://github.com/m000c400/Mitsubishi-CN105-Protocol-Decode) and [SwiCago/HeatPump](https://github.com/SwiCago/HeatPump) (and their communities) for a lot of the decoding work.  There's quite a thread of additional information available in [this issue](https://github.com/SwiCago/HeatPump/issues/39).

All packets have a 5 byte header at the beginning, and a 1 byte checksum at the end.  Most packets seem to have a paired request/response structure.

I would absolutely love any sort of informational contributions anyone has to make this as complete a picture as possible.  Even bytes/packets that aren't useful from an ESPHome standpoint may be useful for other projects.

### Header
|Byte|Purpose|Possible Values|Supported by mUART|
|---|---|---|---|
|0|Sync|0xFC|Yes|
|1|Packet Type|See table below|Most types to some extent|
|2|Unknown|0x01 (others?)|?|
|3|Unknown|0x30 (others?)|?|
|4|Payload Size|0x00-0x10|Yes|

### Packets by Type
* [[(0x5A) Connect Request]]
* [[(0x7A) Connect Response]]
* [[(0x5B) Extended Connect Request]]
* [[(0x7B) Extended Connect Response]]

Get and Set commands use the first byte of the payload to specify the type of getting/setting to be done, so packets are partitioned by this byte as well:

* (0x41) Set Request
  * [[(0x01) Settings]]
  * [[(0x07) Remote Temperature]]
  * [[(0xA7) ?|Set-A7]]
* (0x61) Set Response
* (0x42) Get Request
* (0x62) Get Response

