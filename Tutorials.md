# T1: Framed Membranes

The simplest simulation that can be performed by FreeDTS is a flat membrane (a fluid elastic surface) in a PBC box. To do this, we have to first generate a flat TS file. This can be done by using `GEN` binary. Using this you can generate a TS file in a q file format using the below command line.
```
$path/GEN -box 30 30 100 -type flat -o topol.q
```
This command creates a TS file in q file format with a box size of `50*50*100`. Next, this file name should be added to a topology file name with top extension (here it is named top.top),  and we should add the below line in the top file.
```
topol.q 10 
```
The number in front of the file gives an id to the entire mesh (the value is not important but needs to be unique if multiple files are included). To run a simulation, an input file (with dts extension) is required to define the simulation parameters (see below box and the input file format section).                     
```
Integrator                      = MC
MC_Moves                        = 1 1 1
Initial_Step                    = 1
Final_Step                      = 100000
Display_periodic                = 1000
OutPutEnergy_periodic           = 100
Restart_periodic                = 10000 
Kappa                           = 20 0
OutPutTRJ_TSI                   = 1000  10  TrjTSI
GeneralOutputFilename           = output 
```
Using these two files we are now able to run DTS simulations as:
```
$PATH/DTS -in input.dts -top top.top -seed 76532
```

To make a membrane tensionless, we need to add below command to the input file (such the example in the input file section).
```
Frame_Tension                   = on Position_Rescale 0 5
```
Each run will give multiple outputs. Folder VTU_Frames contains paraview readable files to visualize the evolution of the system. TrjTSI folder provides files in tsi format for analysis of the simulation. output-en.xvg file contains information about system energy, box size (for constant tensions simulations) membrane volume for constant volume simulations (see the vesicle tutorials) …. as a function of the simulation steps.


# Vesicle Simulations

**Perpetrating a Vesicle**
For a simulation of a vesicle, we first need to create a vesicle structure. For this, we use GEN script to generate a tetrahedron and run a short simulation with EllipsoidalShell confinement to shape the tetrahedron into a vesicle. The below command creates a TS file in the shape of tetrahedron. The size of the tetrahedron can be changed by -N option
```
$PATH/GEN -box 50 50 50 -type tetrahedron -N 20 -o topol.q
```
Next, we add the generated TS file to the topology file and run a normal simulation while having below line in the input file (for more see “Membranes in confined spaces” section in the manual).
```
CoupleToRigidWalls              = on EllipsoidalShell  10000  10 10 10  0.01
```
After about 20K steps, you should get a spherical TS file (the run steps may differ for different system) 
 
**Note**: one can easily create a TS file with a spherical shape. However, we prefer this method because it allow us to create a TS file with regular edge size (between range required for DTS simulations) on many different shapes.

![](Tutorial/T2.png)

**Constant Volume Vesicle**
Using the obtain spherical TS file, we can obtain a shape of a vesicle with a constant volume.  For this use the CNV script and convert last frame of the previous simulation into a q file for a new simulation. 
```
$PATH/CNV -in output20.tsi  -o vesicle.q
```

Remove below line from your input file
```
CoupleToRigidWalls              = on EllipsoidalShell  10000  10 10 10  0.01
```
And add below line to the input file (see “Osmotic pressure or fixed volume simulation” section)
```
Volume_Constraint               = on 1000000     0  0.1     0.4
```



