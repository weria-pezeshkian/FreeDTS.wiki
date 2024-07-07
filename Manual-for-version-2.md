# FreeDTS - Version 2 Manual
Development of this version commenced in March 2024. The structure of the code differs significantly from Version 1, enabling easier extension and maintenance of the software.

Version 2 of FreeDTS introduces several enhancements and structural improvements over its predecessor. These changes facilitate a more streamlined development process and ensure greater flexibility for future updates. The core features of FreeDTS Version 2 include:  
* **Enhanced Algorithm Diversity:** Includes algorithms for treating surfaces with open edges, dynamic topology changes, and surfaces with multiple layers of vector fields.
* **User-Friendly Customization:** Users can easily create customized versions tailored to their specific needs and applications.
* **Improved Performance:** Significant enhancements have led to increased speed, improving the efficiency and responsiveness of the software
* **Flexible Energy and Curvature Calculation:** Methods for calculating energy and curvature can be expanded without extensive modifications.
* **Future Parallelization Capability:** Although parallelization of operations is not currently implemented, the revised core structure supports future integration, making it feasible to implement in the near future.

## Compelling The Source Code 
To compile the FreeDTS source code just execute “compile.sh” script.

`./compile.sh`

This will create three binary files: `DTS`, `CNV,` and `GEN`. 
* `DTS` is for running simulations. 
* `GEN` is for generating triangulated files (TS). 
* `CNV` is for converting different file formats.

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

## Input File Options and Format

The input file must have a `.dts` extension. Below are the most common options defined in this file. However, the file may also include additional information such as inclusions and their interactions. Further options are defined in their respective sections.
