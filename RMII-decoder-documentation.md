![RMII decoder: RX and TX frames in full duplex](images/rmii/02-waveform-full-duplex-frames.png)

This script provides RMII (Reduced Media Independent Interface) Ethernet support for [ScanaStudio logic analyzer software](https://www.ikalogic.com/scanastudio/). RMII is the interface between an Ethernet MAC (often inside a microcontroller) and a PHY: a 50 MHz reference clock, a 2-bit data bus and one enable line in each direction.

The main features of this script require **absolutely no programming** knowledge to be used. The RMII script source code can be found here: [rmii.js](https://github.com/ikalogic/ScanaStudio-scripts-v3/blob/master/rmii.js). Please don't hesitate to comment and contribute!

# Script capabilities
This script offers the following features:

* RMII frame decoding, on the receive path, the transmit path or both at the same time
* 100 Mbps and 10 Mbps links
* Timing mode (REF_CLK captured on a channel) and state mode (REF_CLK used as the logic analyzer's sampling clock)
* Ethernet frame fields: preamble, SFD, destination and source MAC addresses, 802.1Q VLAN tag, EtherType / length and payload, with a short summary of ARP and IPv4 (UDP, TCP, ICMP) payloads
* Ethernet FCS (CRC32) verification on every frame
* Frame counting and error statistics, per direction
* Packet View and Hex View output
* RMII trigger sequence
* Demo signal generator

# Compatible logic analyzer devices

This script works with all current Ikalogic logic analyzers:

* [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/) — up to 54 channels, 1 GSPS, with pattern generation. Recommended for RMII: 1 GSPS gives 20 samples per REF_CLK period, and the SP1000G also supports state mode.
* [SP259 / SP259i](https://www.ikalogic.com/logic-analyzers/sp259/intro/) — 9-channel logic analyzer, 250 MHz sampling.
* [SE254](https://www.ikalogic.com/logic-analyzers/se254/intro/) — 4-channel logic analyzer, 250 MHz sampling (one direction at a time).

It also remains compatible with the discontinued [SP209](https://www.ikalogic.com/eol/sp209/) device.

> In timing mode, REF_CLK runs at 50 MHz: use a sampling rate of at least 200 MSPS (4 samples per clock period). The decoder warns in the console when REF_CLK is undersampled.

# Connecting to an RMII bus

| Signal | Direction | Description |
| --- | --- | --- |
| REF_CLK | shared | 50 MHz reference clock. Data is sampled on its rising edge. Not needed in state mode. |
| CRS_DV | PHY → MAC | Carrier sense / receive data valid |
| RXD0, RXD1 | PHY → MAC | Receive data (one dibit per clock, RXD0 is the least significant bit) |
| TX_EN | MAC → PHY | Transmit enable |
| TXD0, TXD1 | MAC → PHY | Transmit data |

Decoding one direction needs 4 channels (3 in state mode), decoding both needs 7 (6 in state mode).

# RMII protocol decoding

Add the decoder from the protocols panel (`Add new… > RMII`). The configuration has two pages.

**Page 1 — RMII configuration**

| Option | Description |
| --- | --- |
| Directions to decode | RX only, TX only, or RX and TX |
| Link speed | 100 Mbps (one dibit per REF_CLK cycle) or 10 Mbps (each dibit held for 10 REF_CLK cycles) |
| Sampling | Timing mode (REF_CLK captured on a channel) or state mode (see below) |
| Display preamble as a decoded item | Shows the preamble length on the waveform |
| Payload display | One item per byte (hex value and ASCII character), or a single summary item for the whole payload |
| Send frame bytes to the HEX view | Every frame byte, from the destination address to the FCS, is added to the Hex View |

**Page 2 — Channel assignment**: select REF_CLK (timing mode only), then the RX and/or TX channels depending on the directions chosen on page 1. When the decoder is added, ScanaStudio offers to rename the channels after the RMII signals.

## Decoded fields

Each frame is shown on the RXD0 (or TXD0) channel, with a sample point on every dibit. The SFD item carries the frame number (`RX #12`, `TX #7`), which is also used in the Packet View.

![Frame header](images/rmii/03-waveform-frame-header.png)

![Header fields of a VLAN tagged frame](images/rmii/04-roi-header-fields-vlan.png)

## FCS verification

The decoder computes the CRC32 of every frame (from the destination address to the end of the payload) and compares it with the received FCS:

* a matching FCS is shown in green, e.g. `FCS: 0xA91B0C2A OK`;
* a wrong FCS is shown in red, with the expected value: `FCS: 0xA2874628 BAD (expected 0xA2864628)`.

![FCS OK at the end of an RX frame, with CRS_DV toggling](images/rmii/06-roi-fcs-ok-crs-dv-toggling.png)

![Wrong FCS](images/rmii/08-roi-fcs-bad.png)

On the receive path, when the PHY loses the carrier before the end of the data, CRS_DV toggles until the last dibit (visible above). The decoder handles this: a frame ends when CRS_DV (or TX_EN) stays low for more than a few dibits.

![RX frame with a bad FCS next to a TX frame with a good FCS](images/rmii/07-waveform-fcs-bad-vs-ok.png)

## Error detection

Besides FCS errors, the following problems are reported in red on the waveform and in the Packet View:

| Error | Meaning |
| --- | --- |
| SFD not found | The enable line was asserted but no Start Frame Delimiter was received |
| False carrier / invalid preamble | Something other than preamble dibits was received before the SFD |
| Truncated frame | The frame is too short to hold the Ethernet header and FCS |
| Alignment error | The frame does not end on a byte boundary (extra dibits) |
| Runt / oversize | The frame is shorter than 64 bytes or longer than 1522 bytes (reported as a warning) |

## Frame counting

Frames are numbered per direction. When decoding completes, the console shows a summary for each direction, for example:

```
RMII RX: 382 frames, 287 FCS OK, 95 FCS errors, 0 other errors
RMII TX: 382 frames, 382 FCS OK, 0 FCS errors, 0 other errors
```

## Packet View

Each frame is a packet with one line per field, and a summary line (source, destination, EtherType, length and FCS status).

![Packet View](images/rmii/09-packet-view.png)

![One frame in the Packet View](images/rmii/13-roi-packet-view-frame.png)

Use the Packet View filters to find problems quickly. For example, typing `BAD` in the content filter lists every frame with a wrong FCS. Double click a line to show it on the waveform.

![Packet View filtered on FCS errors](images/rmii/10-packet-view-fcs-errors-filter.png)

## Hex View

When "Send frame bytes to the HEX view" is enabled, the raw frame bytes are available in the Hex View, with each direction in its own color.

![Hex View](images/rmii/11-hex-view.png)

![ASCII content of two frames](images/rmii/12-roi-hex-view-ascii.png)

## State mode

In state mode, REF_CLK is connected to the logic analyzer's external clock input (the SP1000G state clock channel) and each captured sample is one REF_CLK rising edge. In this mode:

* the device must be set to state mode, sampling on the rising edge of the clock;
* select "State mode" in the decoder's Sampling option: no REF_CLK channel is needed;
* the enable line is latched together with the data, so every sample where CRS_DV / TX_EN is high carries a dibit.

# RMII trigger sequence

To use the RMII trigger, add and configure an RMII decoder first, and check that frames are correctly decoded. Then go to `Trigger > Edit trigger` and select the RMII decoder.

| Trigger | Description |
| --- | --- |
| Any frame (SFD) | Triggers at the end of the Start Frame Delimiter of any frame |
| Destination MAC address | Triggers on frames sent to the given MAC address (e.g. `FF:FF:FF:FF:FF:FF` for broadcasts) |
| EtherType | Triggers on frames with the given EtherType (e.g. `0x0800` for IPv4). Untagged frames only. |

When decoding both directions, choose the direction to trigger on. The MAC address and EtherType triggers follow REF_CLK edge by edge, so they are only available at 100 Mbps in timing mode. At 10 Mbps or in state mode, the trigger fires on the rising edge of CRS_DV / TX_EN.

# Demo signals

On a demo (simulated) device, the script generates RMII traffic: ARP requests and replies, IPv4/UDP frames, VLAN tagged frames, and one RX frame out of four with a deliberately wrong FCS. In RX and TX mode, both directions are active at the same time (full duplex). About 4 ms of traffic is generated at the beginning of the capture.

![Demo capture overview](images/rmii/01-waveform-overview.png)
