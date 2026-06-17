This script provides UART protocol support for [ScanaStudio logic analyzer software](https://www.ikalogic.com/scanastudio/). 

UART (Universal Asynchronous Receiver/Transmitter) is one of the most standard and most used serial communication interfaces. UART is the data link used by many hardware interfaces like RS485 and RS232. Many industrial networks rely on the UART data link, like MODBUS and LIN.

# Script capabilities  
This script offers the following features:

* UART protocol decoding 
* UART signal builder (requires JavaScript code writing)
* Demo signal generator

# Compatible logic analyzer devices

This script works with all current Ikalogic logic analyzers:

* [SP259 / SP259i](https://www.ikalogic.com/logic-analyzers/sp259/intro/) — 9-channel logic analyzer, 250 MHz sampling.
* [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/) — up to 54 channels, 1 GSPS, with pattern generation.
* [SE254](https://www.ikalogic.com/logic-analyzers/se254/intro/) — 4-channel logic analyzer, 250 MHz sampling.

It also remains compatible with the discontinued [SP209](https://www.ikalogic.com/eol/sp209/) and [ScanaQuad / SQ](https://www.ikalogic.com/eol/sq/) devices.

# UART protocol decoding
To decode UART signals, connect your logic analyzer to the UART line (typically the TX and/or RX line), then add the UART decoder to your workspace. Configure the baud rate, the number of data bits, the parity and the number of stop bits so that they match your link. Decoding starts as soon as the decoder is configured and signals are captured.

# UART signal builder
This UART script provides signal builder capability, that is, it can be used by another script to easily build UART frames. Generating the resulting signals requires a device with pattern generation capability, such as the [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/).

⚠️ This feature is for advanced users, who are able to write JavaScript scripts.

# Licence
This document is distributed under the terms of the GNU General Public License GPLv3.

Copyright IKALOGIC SAS 2019-2026

