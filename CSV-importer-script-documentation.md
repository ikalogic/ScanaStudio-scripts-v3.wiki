[CSV importer](https://snag.gy/aZbv1B.jpg)
This signal builder script allows the user to build logic signals directly from a CSV file. In other words, the CSV file is imported into a workspace, and can later be generated using a compatible device.

# Script capabilities  

* Signal builder

# Compatible logic analyzer devices

* [SQ series (ScanaQuad) logic analyzers & pattern generators](https://www.ikalogic.com/pages/logic-analyzer-and-pattern-generator-sq-series).

# Building (importing) signals from a CSV file
To import signal from a CSV file, simply go to the "Signal Builder" menu, and click "add builder". From the list of builder scripts, choose "CSV importer", then select the CSV file to be imported.

## CSV structure

There are two different ways to structure a CSV file and both are supported:
1. Each line in the CSV file represents a different sample. The period of each sample (and also the period of each line in the CSV file) is fixed. ex:
```
0 ; 1 ; 1 ; 1
0 ; 1 ; 1 ; 1
1 ; 1 ; 1 ; 1
1 ; 0 ; 1 ; 1
0 ; 0 ; 1 ; 1
```
2. Each line in the CSV file represents a transition on one or several channels. In this CSV structure, a dedicated column is needed for the timestamp of each transition.

## CSV formats

# Licence
This document is distributed under the terms of the GNU General Public License GPLv3.

Copyright IKALOGIC SAS 2019