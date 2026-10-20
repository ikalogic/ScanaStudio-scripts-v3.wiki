![SPI flash Fast Read Dual Output transaction](images/spi-flash/01-roi-dual-output-read.png)

This script analyzes the instructions of SPI flash memory devices. It interprets SPI signals and displays the meaning of each instruction, its parameters (address, dummy bytes, status register values…) and its data, as defined by the standard SPI flash interface.

This script supports standard SPI transactions, as well as Dual IO and Quad IO SPI. The script source code can be found here: [spi_flash_memory.js](https://github.com/ikalogic/ScanaStudio-scripts-v3/blob/master/spi_flash_memory.js).

# Script capabilities  
This script offers the following features:

* SPI flash instruction decoding, for NOR flash and Micron MT29F (60 series) SPI NAND flash
* Standard, Dual IO and Quad IO SPI
* Packet View output
* Demo signal generator

# Compatible logic analyzer devices

This script works with all current Ikalogic logic analyzers:

* [SP259 / SP259i](https://www.ikalogic.com/logic-analyzers/sp259/intro/) — 9-channel logic analyzer, 250 MHz sampling.
* [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/) — up to 54 channels, 1 GSPS, with pattern generation.
* [SE254](https://www.ikalogic.com/logic-analyzers/se254/intro/) — 4-channel logic analyzer, 250 MHz sampling.

It also remains compatible with the discontinued [SP209](https://www.ikalogic.com/eol/sp209/) and [ScanaQuad / SQ](https://www.ikalogic.com/eol/sq/) devices.

Quad IO SPI needs two more channels (IO2 and IO3), so it is not available on 4-channel devices like the SE254.

# Protocol decoding
To decode SPI flash signals, connect your logic analyzer to the SPI lines of the flash memory, then add the decoder from the protocols panel (`Add new… > SPI Flash memory`). Make sure the channel selection matches the actual connection.

![SPI Flash memory configuration](images/spi-flash/02-config.png)

| Option | Description |
| --- | --- |
| MOSI, MISO, CLOCK, Chip Select | Channels connected to the SPI lines of the flash memory |
| Flash Type | `NOR` (default), or `NAND (Micron MT29F 60 series)` |
| Quad IO > Enable Quad IO SPI | Enables Quad IO decoding. IO0 is the MOSI line and IO1 the MISO line; IO2 and IO3 must be assigned to two more channels. Only shown on devices with more than 4 channels. |
| Display format options | Format of the instruction, address and data fields: HEX (default), unsigned decimal, binary or ASCII. "Number data bytes" adds the index of each data byte. |

The SPI settings are fixed to what SPI flash memories use: SPI mode 0, MSB first, 8-bit words, CS active low. Standard and Dual IO transactions are always decoded.

## Decoded instructions

For each transaction, the decoder shows:

* the instruction name and opcode on the MOSI channel, e.g. `Fast read dual ouput (0x3b)`, or a short form like `FR2O (0x3b)` when there is not enough room;
* the parameters (address, dummy bytes…) and the data bytes, on the channel(s) carrying them: MOSI or MISO in standard SPI, the CLOCK channel in Dual IO and the CS channel in Quad IO (like the [SPI decoder](https://github.com/ikalogic/ScanaStudio-scripts-v3/wiki/SPI-script-documentation)).

![Quad Input Page Program: instruction, address and data](images/spi-flash/03-roi-quad-page-program.png)

For NOR flash, the supported instructions include the usual identification (JEDEC ID, manufacturer/device ID, unique ID, SFDP), read (Read, Fast Read, Dual/Quad output and Dual/Quad I/O fast reads), program and erase (Page Program, Quad Input Page Program, 4K/32K/64K block erase, chip erase), status register, security register, block lock, suspend/resume, power-down and reset instructions.

For Micron MT29F SPI NAND flash, the supported instructions are Reset, Write Enable/Disable, Read ID, Page Read, Read Cache (x1, x2, x4, dual I/O and quad I/O), Program Load and Program Load Random (x1, x2, x4), Program Execute, Block Erase, Get/Set Features and Protect.

## Packet View

Each transaction is a packet in the Packet View, with one line for the instruction, one for each parameter, and one per data byte:

![SPI flash transactions in the Packet View](images/spi-flash/04-packet-view.png)

## Unsupported instructions
When an unknown or unsupported instruction is detected, the decoder shows `Unknown Command` with its opcode:

![Unknown instruction](images/spi-flash/05-roi-unknown-command.png)

This also happens when the wrong flash type is selected. If you believe an instruction should be supported, please send the Ikalogic support team (support@ikalogic.com) the relevant information about it (flash memory part number and datasheet), so that we can add it.

# Licence
This document is distributed under the terms of the GNU General Public License GPLv3.

Copyright IKALOGIC SAS 2019-2026
