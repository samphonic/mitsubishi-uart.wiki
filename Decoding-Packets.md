Packets sent on Mitsubishi's CN105 port seem to follow a general structure, but the specific content is still not entirely well mapped out.  Eventually I'm hoping to have this wiki compile all the known information, but for now here are several sources of packet data:

### Other Data Sources

* **[SwiCago/HeatPump](https://github.com/SwiCago/HeatPump)** - This is the canonical reference for CN105 control for now, and is probably one of the most documented systems to date. 
    * [Issue #39](https://github.com/SwiCago/HeatPump/issues/39) contains a list of packets that have been discovered by the community. 
    * There's also [a chat room](https://app.gitter.im/#/room/#Mitsubishi-Heat-Pump_Lobby:gitter.im) for this that's reasonably active.
* **[m000c400/Mitsubishi-CN105-Protocol-Decode](https://github.com/m000c400/Mitsubishi-CN105-Protocol-Decode)** - Reference for Ecodan/Hot Water Heat Pump Systems
    * Also has [a chat room](https://app.gitter.im/#/room/#Mitsubishi-CN105-Protocol-Decode_community:gitter.im) available.
    * Doesn't focus much on heaters (protocol identifier `0x027A`), but still helpful as a systems reference even if packets aren't applicable.
* **[akamali/mitsubishi_heatpump_emulator](https://github.com/akamali/mitsubishi_heatpump_emulator)** - A relatively feature-filled emulator for CN105 heat pumps; useful for debugging and contains some other interesting research.
* **[akamali/mhk1_mqtt](https://github.com/akamali/mhk1_mqtt)** - Another ready-to-use library with support for MHK1 passthrough.
* **[dlarrick/pykumo](https://github.com/dlarrick/pykumo)** - A library for interfacing with Kumo Cloud. Useful for data association purposes.
* **[echavet/MitsubishiCN105ESPHome](https://github.com/echavet/MitsubishiCN105ESPHome)** - Another ESPHome library with some extra findings.

---

All packets have a 5 byte header at the beginning, and a 1 byte checksum at the end.  Most packets seem to have a paired request/response structure.

I would absolutely love any sort of informational contributions anyone has to make this as complete a picture as possible.  Even bytes/packets that aren't useful from an ESPHome standpoint may be useful for other projects.

A list of strange/unique transmissions is available at [[Interesting Packets]].

### Header
|Byte|Purpose|Possible Values|Supported by mUART|
|---|---|---|---|
|0|Sync|0xFC|Yes|
|1|Packet Type|See table below|Most types to some extent|
|2-3|Protocol Identifier|0x0130|N/A|
|4|Payload Size|0x00-0x10|Yes|

The heat pump and protocol spec will expect a length of 0x01, 0x02, or 0x10 depending on the packet. Most packets will use a length of 0x10 even when the extra bytes are not relevant.

### Packets by Type

* [[(0x5A) Connect Request]]
* [[(0x7A) Connect Response]]
* [[(0x5B) Extended Connect Request]]
* [[(0x7B) Extended Connect Response]]

Get and Set commands use the first byte of the payload to specify the type of getting/setting to be done, so packets are partitioned by this byte as well:

* [[(0x41) Set Request]]
* [[(0x61) Set Response]]
* [[(0x42) Get Request]]
* [[(0x62) Get Response]]

The following packet types have not been observed but are suspected to exist:

* [[(0x50) ???]]
* [[(0x51) ???]]