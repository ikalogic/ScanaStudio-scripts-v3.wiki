![SPI Flash memory transaction Dual IO](https://snag.gy/bFJjYX.jpg)

This script provides analysis for the SPI flash memory devices instructions. It will interpret SPI signals and display instructions significations and per the standard SPI Flash interface specifications.

This scripts supports standard SPI transactions, as well and DUAL and QUAD IO SPI.

# Script capabilities  
This script offers the following features:

* SPI flash interface decoding (Including support for Dual/Quad IO SPI)
* Demo signal generator

# Compatible logic analyzer devices

This script works with all current Ikalogic logic analyzers:

* [SP259 / SP259i](https://www.ikalogic.com/logic-analyzers/sp259/intro/) — 9-channel logic analyzer, 250 MHz sampling.
* [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/) — up to 54 channels, 1 GSPS, with pattern generation.
* [SE254](https://www.ikalogic.com/logic-analyzers/se254/intro/) — 4-channel logic analyzer, 250 MHz sampling.

It also remains compatible with the discontinued [SP209](https://www.ikalogic.com/eol/sp209/) and [ScanaQuad / SQ](https://www.ikalogic.com/eol/sq/) devices.

Note that Quad IO SPI requires at least 6 channels, so it is not available on the 4-channel SE254.

# Protocol decoding
To decode Flash SPI signals, start by connecting your logic analyzer device to your SPI lines, then configure the decoder accordingly, ensuring that the channel selection matches the actual connection of the logic analyzer to the SPI lines.

![SPI Flash memory decoder configuration](https://snag.gy/HzVwiE.jpg)

By default, this script will analyze default SPI (MOSI/MISO based) and Dual IO SPI which uses both MOSI and MISO lines to double the bit rate. To add support for Quad IO operation (that uses two additional data lines, bringing the total number of data lines to 4) you must tick the box "Enable Quad IO SPI" in the "Quad IO" tab as shown in the image above. 

ℹ️ Note that the Quad IO SPI option will only appear on workspaces attached to devices that have enough channels (at least 6), like the [SP259](https://www.ikalogic.com/logic-analyzers/sp259/intro/) or [SP1000G](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/) series.

## Unsupported commands
In case an unknown or an unsupported command is detected, the text "Unknown command" will be displayed on the waveform as shown in the image below:

![Unsupported SPI instruction](https://snag.gy/Sgpr2T.jpg)

If you believe this command should be supported, please provide Ikalogic support team (support@ikalogic.com) with the relevant information about this command so that we can add support for it.

# Licence
This document is distributed under the terms of the GNU General Public License GPLv3.

Copyright IKALOGIC SAS 2019-2026