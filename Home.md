# ScanaStudio scripts user's guide
Many features can be added to [ScanaStudio logic analyzer](https://www.ikalogic.com/logic-analyzers/) software via scripts. Think of those scripts as plugins that add features like:
* Protocol analyzers (decoders)
* Protocol trigger sequences
* Pattern generators / signal builders (for logic analyzers that can generate logic patterns)

This page is a general help page for all scripts that do not have a dedicated help page. For that reason, some sections of this document may not apply to every script.

> ScanaStudio scripts are open source and highly documented. This wiki is mainly meant for the people using the scripts (not the programmers writing new scripts or modifying existing ones). If you're interested in the script API, you can find more information in the [ScanaStudio scripting manual (PDF)](https://cdn.ikalogic.com/docs/man/ScanaStudio-scripting-manual.pdf) and in the [online scripting reference](https://www.ikalogic.com/kb/la-scripting/scripts-02-architecture/).

## Scripts with a dedicated help page
* [1-Wire](https://github.com/ikalogic/ScanaStudio-scripts-v3/wiki/1-Wire-bus-analyzer-documentation)
* [CSV import](https://github.com/ikalogic/ScanaStudio-scripts-v3/wiki/CSV-importer-script-documentation)
* [Frequency Modulation](https://github.com/ikalogic/ScanaStudio-scripts-v3/wiki/Frequency-modulation-script-documentation)
* [I2S](https://github.com/ikalogic/ScanaStudio-scripts-v3/wiki/I2S-decoder-documentation)
* [RMII](https://github.com/ikalogic/ScanaStudio-scripts-v3/wiki/RMII-decoder-documentation)
* [SPI](https://github.com/ikalogic/ScanaStudio-scripts-v3/wiki/SPI-script-documentation)
* [SPI Flash memory](https://github.com/ikalogic/ScanaStudio-scripts-v3/wiki/SPI-Flash-memory-instructions-analyzer)
* [UART](https://github.com/ikalogic/ScanaStudio-scripts-v3/wiki/UART-ScanaStudio-script-documentation)

## Maintaining the list of scripts
At any moment, you can open the script manager from the settings menu (the gear icon, top right corner of ScanaStudio), then "Script manager".

![Settings menu](images/home/01-settings-menu.png)

The script manager lists every script installed on your computer, with its version, authors and capabilities (decoder, trigger, demo signals, pattern generator…). From there you can:

* download new scripts that were published online, and update the installed ones ("Sync all");
* open a script's help page ("Online help");
* create a new script ("New…"), import one ("Import"), or edit a copy of an existing script ("Edit a copy…");
* open your local script folder ("Open local script folder"). This is simply a folder on your computer where all your scripts (JavaScript files) are stored. If you write a script, add it to that folder to make it available in ScanaStudio.

![Script manager](images/home/02-script-manager.png)

## Protocol analyzer
A protocol analyzer is a feature that, as the name implies, helps analyzing signals. A protocol analyzer adds decoded items on top of the logic signals, as shown in the image below:

![SPI words decoded on top of the signals](images/home/03-decoder-on-waveform.png)

To add a protocol analyzer to your ScanaStudio workspace, go to the "Protocols" panel, and click `+ Add new…`. Select a protocol in the list (you can type in the search field to find it quickly): its version, description and capabilities are shown on the right.

![Add new protocol](images/home/04-add-protocol.png)

Click "Next" and configure the protocol settings. If you're not sure about the settings, keep the default ones: you can always open the decoder configuration again to modify them later. When the decoder is added, ScanaStudio may offer to rename the channels after the protocol signals (e.g. MOSI, MISO, SCLK, CS).

Once a protocol is added to your workspace, decoding starts right away. If no signals have been captured yet, decoding starts as soon as new signals are captured. Depending on the script, the decoded data is also available in the Packet View and the Hex View (in the "Views" panel).

## Protocol trigger

Some scripts support the trigger sequence generation feature. A protocol trigger describes a trigger condition that is related to a particular protocol (e.g. a particular word on a serial interface, or a start condition on an I2C bus). In other words, this feature allows the logic analyzer to trigger on specific protocol events (a feature usually found in very expensive high-end tools).

A protocol trigger is tightly related to a protocol decoder. Thus, before configuring the trigger for a specific protocol, start by adding the protocol analyzer to the workspace, configuring it, and checking that it properly decodes some test signals. When a decoder that supports triggering is added, ScanaStudio offers to configure the trigger right away.

To add a trigger, go to the "Trigger" panel and click "Edit trigger…". The configured decoders appear in the list of trigger types, next to the standard trigger types:

![Edit trigger](images/home/05-edit-trigger.png)

Then simply follow the instructions for the type of trigger you're configuring, and click "OK".

## Pattern generator (signal builder)

Some scripts can build logic patterns, which can then be generated by a logic analyzer that supports pattern generation, like the [SP1000G series](https://www.ikalogic.com/logic-analyzers-generators/sp1000g/intro/) (or the discontinued [ScanaQuad / SQ](https://www.ikalogic.com/eol/sq/) devices).

On these devices, the "Pattern Generator" panel is available. Click `+ Add script…` and select a pattern generator script. The image below shows the example of the PWM generator:

![Add pattern generator script](images/home/06-add-pattern-generator.png)

Click "Next", configure the pattern, and click "Add":

![PWM pattern configuration](images/home/07-pwm-config.png)

Use "Preview pattern generation" to see the pattern that will be generated, before generating it.

# Licence
This document is distributed under the terms of the GNU General Public License GPLv3.

Copyright IKALOGIC SAS 2019-2026
