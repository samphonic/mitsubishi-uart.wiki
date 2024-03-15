Packets sent on Mitsubishi's CN105 port seem to follow a general structure, but the specific content is still not entirely well mapped out.  Eventually I'm hoping to have this wiki compile all the known information, but for now here are several sources of packet data:

Has a lot of water-heater related commands: <br> *https://github.com/m000c400/Mitsubishi-CN105-Protocol-Decode* <br>
Other projects that have decoded these packets:<br>
*https://github.com/m000c400/Mitsubishi-CN105-Protocol-Decode* <br>
*https://github.com/SwiCago/HeatPump*<br>
This issue in particular has a lot of exploration of additional packets:<br>
*https://github.com/SwiCago/HeatPump/issues/39* <br>
These threads are long and very poorly searchable, but do contain some additional decoding information: <br>
https://app.gitter.im/#/room/#Mitsubishi-Heat-Pump_Lobby:gitter.im <br>
https://app.gitter.im/#/room/#Mitsubishi-CN105-Protocol-Decode_community:gitter.im

---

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

* [[(0x41) Set Request]]
  * [[(0x01) Settings]]
  * [[(0x07) Remote Temperature]]
  * [[(0xA6) ?|Set-A6]]
  * [[(0xA7) ?|Set-A7]]
  * [[(0xA8) ?|Set-A8]]
  * [[(0xAA) ?|Set-AA]]
* [[(0x61) Set Response]]
* [[(0x42) Get Request]]
* [[(0x62) Get Response]]
  * [[(0x02) Get Settings]]
  * [[(0x06) Get Operation State]]
  * [[(0x09) Get Run Status]]