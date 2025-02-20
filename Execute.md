```
mb_sort
```
if you add the MiniballSort/bin to your PATH variable. You can also add MiniballSort/lib to your (DY)LD_LIBRARY_PATH too.

or
```
./bin/mb_sort
```

The input options are described below

```
use mb_sort with following flags:
        [-i         <vector<string>>: List of input files]
        [-o         <string        >: Output file for histogram file]
        [-s         <string        >: Settings file]
        [-c         <string        >: Calibration file]
        [-r         <string        >: Reaction file]
        [-f                         : Flag to force new ROOT conversion]
        [-e                         : Flag to force new event builder (new calibration)]
        [-source                    : Flag to define an source only run]
        [-ebis                      : Flag to define an EBIS only run, discarding data >4ms after an EBIS event]
        [-midas                     : Flag to define input as MIDAS data type (FEBEX with Daresbury firmware - default)]
        [-mbs                       : Flag to define input as MBS data type (FEBEX with GSI firmware)]
        [-med                       : Flag to define input as MED data type (DGF and MADC)]
        [-anglefit                  : Flag to run the angle fit]
        [-angledata <string        >: File containing 22Ne segment energies]
        [-spy                       : Flag to run the DataSpy]
        [-m         <int           >: Monitor input file every X seconds]
        [-p         <int           >: Port number for web server (default 8030)]
        [-d         <string        >: Directory to put the sorted data default is /path/to/data/sorted]
        [-g                         : Launch the GUI]
        [-h                         : Print this help]
```
