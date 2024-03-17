This page documents captured packets of note that are not yet fully decoded, but may contain something of interest.

## Kumo/MHK2 Heartbeat

The Kumo and MHK2 appear to participate in a special heartbeat exchange every so often. Three such back-to-back transactions are included below:

|Ident|Source|Dest|Packet|Notes|
|-----|------|----|------|-----|
|A1|MHK2|Kumo|`[FC.41.01.30.10] A8 01 1C E0 AB ED 00 00 00 00 00 00 00 00 00 00 [41]`
|A2|Kumo|MHK2|`[FC.61.01.30.10] 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [5E]`
|A3|MHK2|Kumo|`[FC.42.01.30.10] A9 01 1C E0 AB ED 00 00 00 00 00 00 00 00 00 00 [3F]`
|A4|Kumo|MHK2|`[FC.62.01.30.10] A9 1C E0 AB EF 00 00 AD B3 00 07 00 00 00 00 00 [B7]`
|A5|MHK2|Kumo|`[FC.42.01.30.10] AB 01 1C E0 AB ED 00 00 00 00 00 00 00 00 00 00 [3D]`
|A6|Kumo|MHK2|`[FC.62.01.30.10] AB 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [B1]`
||||||
|B1|MHK2|Kumo|`[FC.41.01.30.10] A8 01 1C E0 AB F5 00 00 00 00 00 00 00 00 00 00 [39]`
|B2|Kumo|MHK2|`[FC.61.01.30.10] 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [5E]`
|B3|MHK2|Kumo|`[FC.42.01.30.10] A9 01 1C E0 AB F5 00 00 00 00 00 00 00 00 00 00 [37]`
|B4|Kumo|MHK2|`[FC.62.01.30.10] A9 1C E0 AB F8 00 00 AD B3 00 07 00 00 00 00 00 [AE]`
|B5|MHK2|Kumo|`[FC.42.01.30.10] AB 01 1C E0 AB F5 00 00 00 00 00 00 00 00 00 00 [35]`
|B6|Kumo|MHK2|`[FC.62.01.30.10] AB 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [B1]`
||||||
|C1|MHK2|Kumo|`[FC.41.01.30.10] A8 01 1C E0 AC 03 00 00 00 00 00 00 00 00 00 00 [2A]`
|C2|Kumo|MHK2|`[FC.61.01.30.10] 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [5E]`
|C3|MHK2|Kumo|`[FC.42.01.30.10] A9 01 1C E0 AC 03 00 00 00 00 00 00 00 00 00 00 [28]`
|C4|Kumo|MHK2|`[FC.62.01.30.10] A9 1C E0 AC 06 00 00 AD B3 00 07 00 00 00 00 00 [9F]`
|C5|MHK2|Kumo|`[FC.41.01.30.10] AB 01 1C E0 AC 03 00 00 00 00 00 00 00 00 00 00 [26]`
|C6|Kumo|MHK2|`[FC.62.01.30.10] AB 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [B1]`

<details>
<summary>Another Sequence with More Values</summary>
This packet was captured during dual setpoint mode between a Kumo Cloud and MHK2. Exact parameters were lost, unfortunately, but something interesting may still be lurking.

```
[fc 41 01 30 10] a8 01 1c e1 1b aa 00 00 00 00 00 00 00 00 00 00 [13] 
[fc 61 01 30 10] 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [5e]
[fc 42 01 30 10] a9 01 1c e1 1b aa 00 00 00 00 00 00 00 00 00 00 [11]
[fc 62 01 30 10] a9 1c e1 1b ad 00 01 a4 ad 00 07 00 00 00 00 00 [96]
[fc 42 01 30 10] ab 01 1c e1 1b aa 00 00 00 00 00 00 00 00 00 00 [0f] 
[fc 62 01 30 10] ab 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [b1]
```
</details>

Naively, this appears to be some kind of time and other state synchronization step, but the exact values are undetermined. Note that this packet type is *not* sent unless the MHK2 has detected that it's connected to a Kumo unit (somehow?).

Also of note is that these packets appear to be the only [[(0x42) Get Request]] packets that include a body. It is unclear if this is a bug or if this has a specific meaning/changes behavior of the Kumo unit.

