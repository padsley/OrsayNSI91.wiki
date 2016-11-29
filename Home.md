Welcome to the OrsayNSI91 wiki!

Basic overview of what's occurring.

First of all, the raw Midas files (RXXX_Y) must be converted into sorted ROOT files. This may be done with the Midas2Root code. N.B. there are two possible options for doing this - one sorts the files into the right structure for NPTool processing, one into the raw ROOT trees which are just data lists.

For the version of the analyser which is found in this directory, you need to use the 'old' files. However, if you look carefully, there's a file called 'sorter.cpp' which should do the sorting for you if you tell it what numbers you would like to sort. Ain't that nice.

Instructions for Midas2ROOT: https://github.com/padsley/OrsayNSI91/wiki/MIDAS2ROOT

Instructions for the main sort code: 