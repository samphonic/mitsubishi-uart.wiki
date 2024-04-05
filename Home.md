Welcome to the mitsubishi-uart wiki!

I'm very much looking forward to working with anyone that wants to help improve this project.  This isn't my full-time job, so I can't dedicate *all* my time to it, but I will do what I can to be helpful if anyone wants to request features/changes, or even better: send some PRs 😉.  We especially need:
* Testing on other Mitsubishi units
* Code improvements for validation and edge cases (or even just normal cases that aren't exactly what I have at my house)
* Additional packet information for the [[Decoding Packets]] wiki (I have some more myself, but haven't added it yet)

### Users:
* [[Getting Started]]
* [[Supported Mitsubishi Systems]]

### Developers:
* [[Decoding Packets]]
  * [[Special Data Types]]
  * [[Interesting Packets]]

### Requests For Information

We're particularly interested in getting packet captures for users with the following hardware configurations:

* Set Packets (type 0x41 / 0xA6) packets with more hardware configurations
  * We're specifically interested in users with [MHK1 indoor thermostats](https://mylinkdrive.com/USA/Controls/Remote_Controllers/Legacy_Controls_MandP_Series/MHK1?product), [MOS1 outdoor air/humidity sensors](https://mylinkdrive.com/USA/Controls/Remote_Controllers/Legacy_Controls_MandP_Series/MOS1?product), the [kumo station](https://mylinkdrive.com/USA/Controls/kumo_cloud/kumo_cloud_Devices/PAC_WHS01HC_E?product) (with/without the [outdoor temperature sensor](https://mylinkdrive.com/USA/Controls/kumo_cloud/kumo_cloud_Devices/C7089U1006U?product)), and the [indoor temperature/humidity sensor](https://mylinkdrive.com/USA/Controls/kumo_cloud/kumo_cloud_Devices/PAC_USWHS003_TH_1?product).
  * Please include raw packet data, sensor type, and the current temperature/humidity on the sensor at time of capture!
* Connection (0x7B) packets for mini-split units *with* horizontal vanes
* Packet captures between Kumo and MHK2 units - there's _a lot_ more data (e.g. serial numbers, MHK2 battery state) that don't seem to have a clear notion for where they exist.
    * Packets while the MHK2 has a low battery
    * Packets when a `{"c":{}}` request is sent to the Kumo Cloud local API
* Intensis reports that the horizontal vane has an "auto" mode, but this has not been seen on any OEM hardware or remotes. Information as to whether this actually exists (and appropriate packet captures) would be welcome.