This page documents captured packets of note that are not yet fully decoded, but may contain something of interest.

## Kumo/MHK2 Heartbeat

The Kumo and MHK2 appear to participate in a special heartbeat exchange every so often. Three such back-to-back transactions are included below:

```
[MHK2 -> Kumo] [FC.41.01.30.10] A8 01 1C E0 AB ED 00 00 00 00 00 00 00 00 00 00 [41]
[Kumo -> MHK2] [FC.61.01.30.10] 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [5E]
[MHK2 -> Kumo] [FC.42.01.30.10] A9 01 1C E0 AB ED 00 00 00 00 00 00 00 00 00 00 [3F]
[Kumo -> MHK2] [FC.62.01.30.10] A9 1C E0 AB EF 00 00 AD B3 00 07 00 00 00 00 00 [B7]
[MHK2 -> Kumo] [FC.42.01.30.10] AB 01 1C E0 AB ED 00 00 00 00 00 00 00 00 00 00 [3D]
[Kumo -> MHK2] [FC.62.01.30.10] AB 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [B1]

[MHK2 -> Kumo] [FC.41.01.30.10] A8 01 1C E0 AB F5 00 00 00 00 00 00 00 00 00 00 [39]
[Kumo -> MHK2] [FC.61.01.30.10] 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [5E]
[MHK2 -> Kumo] [FC.42.01.30.10] A9 01 1C E0 AB F5 00 00 00 00 00 00 00 00 00 00 [37]
[Kumo -> MHK2] [FC.62.01.30.10] A9 1C E0 AB F8 00 00 AD B3 00 07 00 00 00 00 00 [AE]
[MHK2 -> Kumo] [FC.42.01.30.10] AB 01 1C E0 AB F5 00 00 00 00 00 00 00 00 00 00 [35]
[Kumo -> MHK2] [FC.62.01.30.10] AB 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [B1]

[MHK2 -> Kumo] [FC.41.01.30.10] A8 01 1C E0 AC 03 00 00 00 00 00 00 00 00 00 00 [2A]
[Kumo -> MHK2] [FC.61.01.30.10] 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [5E]
[MHK2 -> Kumo] [FC.42.01.30.10] A9 01 1C E0 AC 03 00 00 00 00 00 00 00 00 00 00 [28]
[Kumo -> MHK2] [FC.62.01.30.10] A9 1C E0 AC 06 00 00 AD B3 00 07 00 00 00 00 00 [9F]
[MHK2 -> Kumo] [FC.41.01.30.10] AB 01 1C E0 AC 03 00 00 00 00 00 00 00 00 00 00 [26]
[Kumo -> MHK2] [FC.62.01.30.10] AB 01 00 00 00 00 00 00 00 00 00 00 00 00 00 00 [B1]
```

Naively, this appears to be some kind of time and other state synchronization step, but the exact values are undetermined. Note that this packet type is *not* sent unless the MHK2 has detected that it's connected to a Kumo unit (somehow?)