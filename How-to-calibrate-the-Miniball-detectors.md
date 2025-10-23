Sort the source data with the `-source` flag which will speed things up and reduce file sizes.

Sum the output files, which have the naming convention `RX_Y_source.root`, using `hadd` to get the maximum statistics.

Miniball is in SFP 0 and most important are the cores, which are in channels 0 and 9 of boards 0-11.