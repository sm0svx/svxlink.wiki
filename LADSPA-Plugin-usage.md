# Introduction

## Needed packages

`  sudo apt install swh-plugins tap-plugins ladspa-sdk`

## Configuration examples

In the Tx section in svxlink.conf add the configuration parameter LADSPA_PLUGINS.

Examples:

```
[Tx1]
LADSPA_PLUGINS=hpf:1000,@Tx1_Compressor


[Tx1_Compressor]
LABEL=tap_dynamics_m
Attack=4
Release=500
Offset_Gain=15
Makeup_Gain=15
Function=13
```

[Information about TAP Dynamics](https://tomscii.sig7.se/tap-plugins/ladspa/dynamics.html)