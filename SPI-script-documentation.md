

This script provides SPI protocol support for [ScanaStudio logic analyzer software](https://www.ikalogic.com/pages/scanastudio-logic-analyzer-software).

⚠️ Document still being written, thanks for your understanding!

# Script capabilities  
This script offer the following features:

* SPI protocol decoding
* SPI trigger sequence
* SPI signal builder
* Demo signal generator

# Compatible logic analyzer devices

* [SP209 series logic analyzers](https://www.ikalogic.com/pages/logic-analyzer-sp-series-sp209).
* [SQ series (ScanaQuad) logic analyzers & pattern generators](https://www.ikalogic.com/pages/logic-analyzer-and-pattern-generator-sq-series).
* [ScanaPLUS (V1 and V2) logic analyzers](https://www.ikalogic.com/pages/discontinued-products).

# SPI protocol decoding
To decode SPI signals, start by connecting you your Logic Analyzer device to to your SPI system, then configure the SPI decoder accordingly, ensuring that the channels selection matches the actual connection of the Logic Analyzer to the SPI lines.

![](https://snag.gy/aW1mzd.jpg)

Please click on "SPI Mode configuration" and "Advanced options" tab to further customize and adjust the SPI decoder.

The way words are displayed on the screen can be changed by clicking on the "Output format" tab.

# SPI trigger sequence

To use the SPI trigger, one must first add and configure an SPI decoder to the ScanaStudio workspace. Since the SPI trigger relies on the configuration of the SPI decoder, we recommend that the user checks that valid SPI frames are decoded before attempting to configure the SPI trigger.

Once the SPI decoder is added to the workspace and correctly configured, you can add SPI trigger by going to `Trigger > Edit trigger > SPI`. The SPI trigger should look like the image below:
 
![](https://snag.gy/pEJc3L.jpg)

Simply click on one of the tabs to choose a trigger alternative (and configure it if needed), then click on "OK" to save your choices.

## Trigger on any word
This trigger alternatives is used, as the name implies, to trigger when any valid SPI word is detected. That implies that correct CS (Chip Select) signals are detected, and at least one word of data was clocked. The number of clock cycles to consider a valid word depends on the decoder configuration (more precisely, the "bits per word" field).

## Trigger on word value
This trigger alternative provides more control over the exact data word to be targeted by the trigger engine. To use this trigger, the exact word value must be given (in any format, whether it's decimal or hexadecimal) and the channel (MOSI or MISO) must be selected. 

Also, it's mandatory to specify the order of the that word in an SPI frame (that is, the order of the word after the active CS edge). The order is 0-based, that is, the first word's order is "0".

# SPI signal builder
This SPI script provides signal builder support, that is, it can be used from another script to easily build SPI frames. 
⚠️ This feature is for advanced users, who are able to write some simple scripts.

## Importing and configuring the SPI signal builder
To import the SPI signal builder info your `on_build_signals()` functions, simply write:

```js
var spi_builder = ScanaStudio.load_builder_object("spi.js")
```
Before the `spi_builder` object can be used, it must be correctly configured via the `config()` function:

```js
spi_builder.config(ch_mosi,ch_miso,ch_clk,ch_cs,bit_order,cpol,cpha,nbits,cspol,sample_rate,clk_frequency)
```
Here is a full list of the parameters of this functions and their meaning:

Parameter | Description
----|--------
ch_mosi | Index of the MOSI channel (0-based)
ch_miso | Index of the MISO channel (0-based)
ch_clk | Index of the Serial CLK channel (0-based)
ch_cs | Index of the CS (Chip select) channel (0-based)
bit_order | 0 = MSB first, 0 = LSB first
cpol | Clock polarity (0 = clock LOW when inactive)
cpha | Clock phase (0 = Data samples on leading edge)
nbits | Number of bits per word
cspol | CS (chip select) polarity (0 = active low)
sample_rate | Device sampling rate (can be retrieved using `ScanaStudio.builder_get_sample_rate()`
clk_frequency  | Frequency of the SPI serial clock line.

For an example usage of the SPI builder object, please take a look at the `on_build_demo_signals()` function in [spi.js](https://github.com/ikalogic/ScanaStudio-scripts-v3/blob/master/spi.js) file.

## Configure the SPI signal builder




# Licence
This document is distributed under the terms of the GNU General Public License GPLv3.

Copyright IKALOGIC SAS 2019

