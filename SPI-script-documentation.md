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

# Licence
This document is distributed under the terms of the GNU General Public License GPLv3.

Copyright IKALOGIC SAS 2019

