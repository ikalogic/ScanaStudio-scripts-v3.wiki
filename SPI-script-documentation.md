![SPI frame decoded on MOSI and MISO](images/spi/01-waveform.png)

This script provides SPI protocol support for [ScanaStudio logic analyzer software](https://www.ikalogic.com/scanastudio/). 

The main features of this script require **absolutely no programming** knowledge to be used. Some advanced features, like the SPI signal builder, require some basic JavaScript knowledge. The SPI script source code can be found here: [spi.js](https://github.com/ikalogic/ScanaStudio-scripts-v3/blob/master/spi.js). Please don't hesitate to comment and contribute!

# Script capabilities  
This script offers the following features:

* SPI protocol decoding, including Dual IO and Quad IO (multi-IO) SPI
* Decoding without a Chip Select line (timeout based)
* SPI trigger sequence
* SPI signal builder (for other scripts)
* Demo signal generator

# Compatible logic analyzer devices

This script works with all current Ikalogic logic analyzers:

* [SP259 / SP259i](https://www.ikalogic.com/logic-analyzers/sp259/intro/) — 9-channel logic analyzer, 250 MHz sampling.
* [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/) — up to 54 channels, 1 GSPS, with pattern generation.
* [SE254](https://www.ikalogic.com/logic-analyzers/se254/intro/) — 4-channel logic analyzer, 250 MHz sampling.

It also remains compatible with the discontinued [SP209](https://www.ikalogic.com/eol/sp209/) and [ScanaQuad / SQ](https://www.ikalogic.com/eol/sq/) devices.

# SPI protocol decoding
To decode SPI signals, connect your logic analyzer to the SPI bus, then add the SPI decoder from the protocols panel (`Add new… > SPI`). Make sure the channel selection matches the actual connection. When the decoder is added, ScanaStudio offers to rename the channels to MOSI, MISO, SCLK and CS.

![SPI configuration](images/spi/03-config.png)

| Option | Description |
| --- | --- |
| MOSI (Master Out) Line | Channel connected to MOSI |
| MISO (Slave Out) Line | Channel connected to MISO |
| CLOCK Line | Channel connected to the serial clock (SCLK) |
| Chip Select (Slave select) | Channel connected to CS |
| Bit Order | Most significant bit first (MSB) or least significant bit first (LSB) |

The other settings are grouped in sections that can be expanded:

![SPI mode and output format](images/spi/04-config-mode-format-advanced.png)

| Section | Option | Description |
| --- | --- | --- |
| SPI Mode configuration | Clock polarity | CPOL = 0 (clock low when inactive) or CPOL = 1 (clock high when inactive) |
| | Clock phase | CPHA = 0 (data sampled on the leading clock edge) or CPHA = 1 (data sampled on the trailing edge) |
| Output format | HEX, ASCII, Unsigned decimal, Binary | Formats shown for each word. Several formats can be selected at once (HEX is selected by default). |
| Advanced options | Bits per word | 2 to 64 bits, 8 by default |
| | Chip Select | CS polarity: active low (default) or active high |
| | MOSI/MISO options | Decode both lines, or ignore the MOSI or the MISO line |
| Ignore Chip Select / Slave select | Ignore CS and rely on timeout below | Use this when the CS line is not available: a new frame starts when the clock stays idle longer than the timeout |
| | Max idle clock time (timeout) | Clock idle time that ends a frame (5 µs by default) |

Each decoded word is shown on the MOSI and MISO channels, in the formats chosen above:

![SPI words in HEX and ASCII](images/spi/02-roi-words-ascii.png)

If the capture starts in the middle of a frame, the decoder shows `Warning: CS leading edge is missing!` on the CS channel.

## Dual/Quad IO SPI
This decoder can also analyze Dual IO and Quad IO SPI transactions (also called multi-IO), as used by many serial flash memories. These modes are set in the "Dual/Quad IO" section:

![Dual/Quad IO configuration](images/spi/05-config-dual-quad-io.png)

* In Dual IO, IO0 is the MOSI line and IO1 is the MISO line. Decoded Dual IO words are displayed on the **CLOCK** channel.
* In Quad IO, IO2 and IO3 must be assigned to two more channels. Decoded Quad IO words are displayed on the **CS** channel.

Regular MOSI/MISO words are still displayed on the MOSI and MISO channels, whatever the multi-IO mode. The reason for this is that most SPI devices use a mix of regular MOSI/MISO transactions and multi-IO transactions. If you need to fully analyze the transactions of an SPI flash memory, have a look at the [SPI Flash memory analyzer](https://github.com/ikalogic/ScanaStudio-scripts-v3/wiki/SPI-Flash-memory-instructions-analyzer).

> Quad IO needs IO2 and IO3 channels, so it is only offered on devices with more than 4 channels. On 4-channel devices, this section is called "Dual IO".

# SPI trigger sequence
To use the SPI trigger, first add an SPI decoder to the workspace. The SPI trigger relies on the configuration of the SPI decoder (channels, CPOL, CPHA, bit order, bits per word and CS polarity), so we recommend checking that test signals are correctly decoded before configuring the trigger.

Then go to `Trigger > Edit trigger…` and select the SPI decoder in the list:

![SPI trigger](images/spi/06-trigger-any-word.png)

Choose one of the trigger alternatives in "Select trigger alternative", then click "OK".

> The SPI trigger supports standard MOSI/MISO signals only (Dual and Quad IO modes are not supported), and it needs the CS line: it cannot be used with "Ignore CS".

## Trigger on any word
This alternative triggers when any valid SPI word is detected, regardless of its value. In other words, a CS active edge must be detected, followed by at least one complete data word.

## Trigger on word value
This alternative triggers on a specific data word:

| Field | Description |
| --- | --- |
| Channel | MOSI or MISO |
| Trigger word value | The word to trigger on, as a decimal value (`65`), a hex value (`0x41`) or an ASCII character (`'A'`) |
| Word position in the frame | Position of the word after the CS active edge. The first word is at position 0, and the position can be up to 32. |

The exact position of the word in the frame must be known. As an example, the configuration below triggers on the second MISO word of a frame (position 1) when its value is `0x33`:

![SPI trigger on a word value](images/spi/07-trigger-word-value.png)

# SPI signal builder
This SPI script provides a signal builder object, that is, it can be used from another script to easily build SPI frames. The signals can then be generated by a device with pattern generation capability, like the [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/).

⚠️ This feature is for advanced users, who are able to write JavaScript scripts.

## Importing and configuring the SPI signal builder
To import the SPI signal builder into your script (e.g. in your `on_build_signals()` function), simply write:

```js
var spi_builder = ScanaStudio.load_builder_object("spi.js");
```
Before the `spi_builder` object can be used, it must be configured via the `config()` function:

```js
spi_builder.config(ch_mosi, ch_miso, ch_clk, ch_cs,
                   bit_order, cpol, cpha, nbits, cspol,
                   sample_rate, clk_frequency);
```
Here is a full list of the parameters of this function and their meaning:

Parameter | Description
----|--------
ch_mosi | Index of the MOSI channel (0-based)
ch_miso | Index of the MISO channel (0-based)
ch_clk | Index of the serial clock channel (0-based)
ch_cs | Index of the CS (Chip Select) channel (0-based)
bit_order | 0 = MSB first, 1 = LSB first
cpol | Clock polarity (0 = clock low when inactive)
cpha | Clock phase (0 = data sampled on the leading edge)
nbits | Number of bits per word **minus 2** (this is the index of the "Bits per word" list of the decoder, which starts at 2 bits). For 8-bit words, use `6`.
cspol | CS (chip select) polarity (0 = active low)
sample_rate | Device sampling rate (can be retrieved using `ScanaStudio.builder_get_sample_rate()`)
clk_frequency | Clock toggling rate: the generated SCLK frequency is `clk_frequency / 2`

To build Dual IO or Quad IO words, also call `config_multi_io()` after `config()`:

```js
spi_builder.config_multi_io(ch_io0, ch_io1, ch_io2, ch_io3, quad_io); // quad_io: true or false
```

## Using the SPI signal builder
Once configured, the SPI builder object offers the following functions:

Function | Description
----|--------
`put_silence(time_s)` | Keeps all lines at their last level for `time_s` seconds (1 sample if `time_s` is 0). If it is the first function called, the idle levels are used.
`put_start()` | CS goes from the idle to the active state
`put_stop()` | CS goes from the active to the idle state
`put_word(mosi, miso)` | Generates one word on MOSI and one word on MISO at the same time
`put_word_dual(w)` | Generates one Dual IO word (requires `config_multi_io()`)
`put_word_quad(w)` | Generates one Quad IO word (requires `config_multi_io()` with `quad_io` set to true)

## Example
```js
function on_build_signals()
{
  var spi_builder = ScanaStudio.load_builder_object("spi.js");
  // MOSI = CH1, MISO = CH2, SCLK = CH3, CS = CH4, MSB first, mode 0, 8 bits, CS active low
  spi_builder.config(0, 1, 2, 3, 0, 0, 0, 6, 0, ScanaStudio.builder_get_sample_rate(), 2e6);
  spi_builder.put_silence(10e-6);
  spi_builder.put_start();
  spi_builder.put_silence(1e-6); // 1 us
  spi_builder.put_word(0xAA, 0x55);
  spi_builder.put_silence(1e-6);
  spi_builder.put_stop();
  spi_builder.put_silence(10e-6);
}
```

For a full working example of the SPI builder object, see the `on_build_demo_signals()` function in [spi.js](https://github.com/ikalogic/ScanaStudio-scripts-v3/blob/master/spi.js). Another example is the [SPI Flash memory](https://github.com/ikalogic/ScanaStudio-scripts-v3/blob/master/spi_flash_memory.js) script, which uses the SPI builder object to build its demo signals.

# Licence
This document is distributed under the terms of the GNU General Public License GPLv3.

Copyright IKALOGIC SAS 2019-2026
