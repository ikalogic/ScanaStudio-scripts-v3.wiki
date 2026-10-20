![1-Wire frames decoded](images/1-wire/01-waveform.png)

This script provides 1-Wire protocol support for [ScanaStudio logic analyzer software](https://www.ikalogic.com/scanastudio/). The script source code can be found here: [1-wire.js](https://github.com/ikalogic/ScanaStudio-scripts-v3/blob/master/1-wire.js).

# Script capabilities  
This script offers the following features:

* 1-Wire protocol decoding, at regular and overdrive speed: reset and presence pulses, ROM commands, ROM codes (family, serial number and CRC check) and data bytes
* Packet View output
* Trigger on 1-Wire frames (master reset pulse), with or without slave presence, or on a specific byte
* 1-Wire signal builder (requires JavaScript code writing)
* Demo signal generator

# Compatible logic analyzer devices

This script works with all current Ikalogic logic analyzers:

* [SP259 / SP259i](https://www.ikalogic.com/logic-analyzers/sp259/intro/) — 9-channel logic analyzer, 250 MHz sampling.
* [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/) — up to 54 channels, 1 GSPS, with pattern generation.
* [SE254](https://www.ikalogic.com/logic-analyzers/se254/intro/) — 4-channel logic analyzer, 250 MHz sampling.

It also remains compatible with the discontinued [SP209](https://www.ikalogic.com/eol/sp209/) and [ScanaQuad / SQ](https://www.ikalogic.com/eol/sq/) devices.

# 1-Wire protocol decoding
To decode 1-Wire signals, connect your logic analyzer to the 1-Wire bus, then add the 1-Wire decoder from the protocols panel (`Add new… > 1-Wire`).

![1-Wire configuration](images/1-wire/02-config.png)

| Option | Description |
| --- | --- |
| Channel to decode | The channel connected to the 1-Wire bus |
| 1-Wire Speed | Regular speed (default) or Overdrive speed. It's important to select the speed used on the bus. |
| Display format | Format of the decoded bytes: Decimal, HEX (default) or Binary |
| Display decoded data in ASCII format when possible | Also shows the ASCII character of data bytes |

The decoder follows the 1-Wire transaction sequence and displays:

* the master reset pulse (with its duration) and the slave presence pulse (or `SLAVE PRESENCE MISSING` when no slave answered);
* the ROM command: `READ ROM`, `MATCH ROM`, `SKIP ROM`, `SEARCH ROM`, `ALARM SEARCH`, `OVERDRIVE MATCH ROM`, `OVERDRIVE SKIP ROM`;
* the 64-bit ROM code (family code, serial number and CRC), and the data bytes that follow.

![Reset, presence and MATCH ROM command](images/1-wire/03-roi-reset-presence-rom.png)

The CRC of each ROM code is checked: a correct CRC is shown in green, a wrong one in red.

## Packet View

Each 1-Wire transaction is shown in the Packet View, with its reset and presence pulses, ROM command, ROM code (family, serial number and CRC) and data bytes. Wrong CRCs are highlighted in red:

![1-Wire transactions in the Packet View](images/1-wire/04-packet-view.png)

# 1-Wire trigger sequence
To use the 1-Wire trigger, first add a 1-Wire decoder to the workspace and check that test signals are correctly decoded (the trigger uses the channel and speed of the decoder). Then go to `Trigger > Edit trigger…` and select the 1-Wire decoder in the list.

![1-Wire trigger](images/1-wire/05-trigger.png)

| Trigger type | Description |
| --- | --- |
| Trigger on any valid frame | Triggers on the master reset pulse. When "Only frame with presence bit answered by slaves" is checked (default), the trigger also waits for a slave presence pulse. |
| Trigger on specific word | Triggers on a byte, given as a decimal value (`65`), a hex value (`0x41`) or an ASCII character (`'A'`) |

# 1-Wire signal builder
This 1-Wire script provides a signal builder object, that is, it can be used by another script to easily build 1-Wire transactions. 

⚠️ This feature is for advanced users, who are able to write JavaScript scripts.

Please note that to generate signals, you need a device that is capable of generating signals, like the [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/) (or the discontinued [ScanaQuad / SQ](https://www.ikalogic.com/eol/sq/) devices).

## Importing and configuring the 1-Wire signal builder
To import the 1-Wire signal builder into your script (e.g. in your `on_build_signals()` function), simply write:

```js
var onewire_builder = ScanaStudio.load_builder_object("1-wire.js");
```
Before the `onewire_builder` object can be used, it must be configured via the `config()` function:

```js
onewire_builder.config(ch, speed, sampling_rate);
```
Here is a full list of the parameters of this function and their meaning:

Parameter | Description
----|--------
ch | Target channel for the 1-Wire signals to be built (0-based)
speed | 0 for regular speed, 1 for overdrive speed
sampling_rate | The sampling rate of the generated signals: use `ScanaStudio.builder_get_sample_rate()`

## Using the 1-Wire signal builder
Once configured, the builder object can be used by calling these functions:

Function | Description
----|--------
`put_silence(t)` | Builds an idle (high) period of `t` seconds
`put_reset()` | Builds a master reset pulse
`put_presence(p)` | Builds the presence time slot. `p` is the line level during the slot: **0 = a slave answers (presence)**, 1 = no presence.
`put_bit(b)` | Builds one bit time slot
`put_byte(data)` | Builds one byte, LSB first
`put_reset_rng()`, `put_presence_rng(p)`, `put_bit_rng(b)`, `put_byte_rng(data)` | Same as above, with random timings within the 1-Wire limits (useful to test decoders)

The example below shows how to generate a 1-Wire transaction:

```js
function on_build_signals()
{
  var onewire_builder = ScanaStudio.load_builder_object("1-wire.js");
  var ch = 0;
  var speed = 0;
  var sampling_rate = ScanaStudio.builder_get_sample_rate();
  onewire_builder.config(ch, speed, sampling_rate);
  onewire_builder.put_silence(10e-6); // 10 us silence
  onewire_builder.put_reset();
  onewire_builder.put_presence(0);    // a slave answers
  onewire_builder.put_byte(0xCC);     // SKIP ROM
  onewire_builder.put_byte(0x44);     // e.g. start a temperature conversion
  onewire_builder.put_silence(100e-6);
}
```

# Licence
This document is distributed under the terms of the GNU General Public License GPLv3.

Copyright IKALOGIC SAS 2019-2026
