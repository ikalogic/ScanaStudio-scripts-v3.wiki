![I2S protocol decoder](https://snag.gy/I1WOnA.jpg)

This script provides I2S protocol support for [ScanaStudio logic analyzer software](https://www.ikalogic.com/scanastudio/). 

> I²S (Inter-IC Sound), pronounced eye-squared-ess, is an electrical serial bus interface standard used for connecting digital audio devices together. (Wikipedia)

# Script capabilities  
This script offers the following features:

* I2S protocol decoding 
* I2S signal builder (requires JavaScript code writing)
* Demo signal generator

# Compatible logic analyzer devices

This script works with all current Ikalogic logic analyzers:

* [SP259 / SP259i](https://www.ikalogic.com/logic-analyzers/sp259/intro/) — 9-channel logic analyzer, 250 MHz sampling.
* [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/) — up to 54 channels, 1 GSPS, with pattern generation.
* [SE254](https://www.ikalogic.com/logic-analyzers/se254/intro/) — 4-channel logic analyzer, 250 MHz sampling.

It also remains compatible with the discontinued [SP209](https://www.ikalogic.com/eol/sp209/) and [ScanaQuad / SQ](https://www.ikalogic.com/eol/sq/) devices.

# I2S protocol decoding
To decode I2S signals, start by connecting your logic analyzer device to your I2S system, then configure the I2S decoder accordingly, ensuring that the channel selection matches the actual connection of the logic analyzer to the I2S lines (WS, SD, SCK).

Please note that this decoder does not require the number of bits to be configured: It will automatically detect this information from the I2S signals.

# I2S signal builder
This I2S script provides signal builder capability, that is, it can be used by another script to easily build I2S frames. 

⚠️ This feature is for advanced users, who are able to write JavaScript scripts.

## Importing and configuring the I2S signal builder
To import the I2S signal builder into your `on_build_signals()` functions, simply write:

```js
var i2s_builder = ScanaStudio.load_builder_object("i2s.js") //i2s_builder can be any other name
```
Before the `i2s_builder` object can be used, it must be correctly configured via the `config()` function:

```js
i2s_builder.config(ch_sd,ch_sck,ch_ws,nbits,sample_rate,audio_sample_rate);
```
Here is a full list of the parameters of this functions and their meaning:

Parameter | Description
----|--------
ch_sd | SD channel number (0-based)
ch_sck | SCK channel number (0-based)
ch_ws | WS channel number (0-based)
nbits | Number of bits per word (e.g.: 24)
sample_rate | Logic analyzer / Signal generator device sampling rate
audio_sample_rate | Sample rate of the audio signal (e.g. 44100).

## using the I2S signal builder
Once correctly configured, the I2S builder object can be used by calling this function:

### put_stereo(wr,wl)
This function can be used to generate a full I2S frame. The parameters `wr` and `wl` represent the audio samples for the right and left channels respectively. This functions needs to be called repeatedly in order to generate valid I2S signals. 

The example below shows how to generate a 1KHz Sine wave tone:

```js
  var i2s_builder = ScanaStudio.load_builder_object("i2s.js");
  var ch_sd = 0;
  var ch_ws = 2;
  var ch_sck = 3;
  i2s_builder.config(
    ch_sd,
    ch_sck,
    ch_ws,
    24,
    ScanaStudio.builder_get_sample_rate(),
    22.05e3); //22.05 KHz audio sampling rate

  var a = 0;
  var angle_increment = (Math.PI * 2)/(22.05);
  var amp = 1e3; //Amplitude
  var audio;

  while (ScanaStudio.builder_get_samples_acc(ch_sck) < samples_to_build)
  {
    audio = Math.sin(a) * amp;
    i2s_builder.put_stereo(audio,audio);
    a += angle_increment;
    if (a > Math.PI*2) a -= Math.PI*2;
    if (ScanaStudio.abort_is_requested())
    {
      break;
    }
  }
```

# Licence
This document is distributed under the terms of the GNU General Public License GPLv3.

Copyright IKALOGIC SAS 2019-2026

