![1-Wire protocol documentation](https://snag.gy/xTObzu.jpg)

This script provides 1-Wire protocol support for [ScanaStudio logic analyzer software](https://www.ikalogic.com/scanastudio/). 

# Script capabilities  
This script offers the following features:

* 1-Wire protocol decoding 
* Trigger on 1-Wire start, with or without slave presence, or on a specific byte
* 1-Wire signal builder (requires JavaScript code writing)
* Demo signal generator

# Compatible logic analyzer devices

This script works with all current Ikalogic logic analyzers:

* [SP259 / SP259i](https://www.ikalogic.com/logic-analyzers/sp259/intro/) — 9-channel logic analyzer, 250 MHz sampling.
* [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/) — up to 54 channels, 1 GSPS, with pattern generation.
* [SE254](https://www.ikalogic.com/logic-analyzers/se254/intro/) — 4-channel logic analyzer, 250 MHz sampling.

It also remains compatible with the discontinued [SP209](https://www.ikalogic.com/eol/sp209/) and [ScanaQuad / SQ](https://www.ikalogic.com/eol/sq/) devices.

# 1-Wire protocol decoding
To decode 1-Wire signals, start by connecting your logic analyzer device to your 1-Wire bus, then configure the 1-Wire decoder accordingly.

It's important to select the correct 1-Wire speed (Standard or overdrive).

# 1-Wire signal builder
This 1-Wire script provides signal builder capability, that is, it can be used by another script to easily build 1-Wire transactions. 

⚠️ This feature is for advanced users, who are able to write JavaScript scripts.

Please note that to generate signals, you need a device that is capable of generating signals, like the [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/) (or the discontinued [ScanaQuad / SQ](https://www.ikalogic.com/eol/sq/) devices).

## Importing and configuring the 1-Wire signal builder
To import the 1-Wire signal builder into your `on_build_signals()` functions, simply write:

```js
var onewire_builder = ScanaStudio.load_builder_object("1-wire.js");
```
Before the `onewire_builder` object can be used, it must be correctly configured via the `config()` function:

```js
onewire_builder.config(ch,speed,sampling_rate);
```
Here is a full list of the parameters of this functions and their meaning:

Parameter | Description
----|--------
ch | Target channel for the 1-Wire signals to be built (0-based)
speed | 0 for standard speed, 1 for overdrive speed.
sampling_rate | fill this parameter with the sampling rate of the generation by using ScanaStudio.builder_get_sample_rate()

## using the 1-wire signal builder
Once correctly configured, the builder object can be used by calling those functions:

* put_silence(s): builds a silence (idle) period. The number of samples in that idle period is defined by the parameter "s" and by the sampling_rate parameter: nb_sample = s*sampling_rate 
* put_reset(): builds a reset pulse
* builder.put_presence(p): builds a presence pulse (with p = the presence value, 0 or 1)
* put_byte(data): builds a 1-wire byte defined by parameter "data".

The example below shows how to generate a 1-Wire transaction :

```js
  var onewire_builder = ScanaStudio.load_builder_object("1-wire.js");
  var ch = 0;
  var speed = 0;
  var sampling_rate = ScanaStudio.builder_get_sample_rate();
  onewire_builder.config(ch,speed,sampling_rate ); 
  onewire_builder.put_silence(10e-6); //10 us silence
  onewire_builder.put_reset();
  onewire_builder.put_presence(0);
  onewire_builder.put_byte(0x55);
```

# Licence
This document is distributed under the terms of the GNU General Public License GPLv3.

Copyright IKALOGIC SAS 2019-2026

