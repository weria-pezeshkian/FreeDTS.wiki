FreeDTS - Version 2 Manual

Started 2024

## Command line options
With `$PATH/DTS --help` or `$PATH/DTS -h` all the command line options can be seen
Identifier | Type | Default   value | Description
-- | -- | -- | --
-in | string | Input.dts | input   file name
-top | string | topology.top | Topology   file name
-b | int | 1 | initial   time step
-e | int | 100 | final   time step
-seed | int | 36723 | Random   number seed
-defout | string | output | A   general string for label a specific run
-ndx | string | Index.inx | Index   file name
-restart | string | NO | restart   file name
-nt | int | 1 | number of the threads to be used (only relevant in some special cases). 

