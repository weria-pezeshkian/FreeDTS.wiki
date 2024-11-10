# Advances in Molecular Modelling Workshop 2024
Welcome to the FreeDTS Tutorial section of the Advances in Molecular Modeling Workshop 2024! This guide is here to introduce you to FreeDTS Version 2 and show you how to simulate membranes at the mesoscale. In a series of tutorials, you’ll progressively learn to set up, run, and analyze FreeDTS simulations, beginning with basic examples and advancing to more complex scenarios. The final tutorial even covers modifying the FreeDTS source code for custom simulation needs.
## List of the tutorials
- [Vesicle](#vesicle)
- [Framed membrane](#framed-membrane)
- [Proteins](#proteins)
- [Custom simulation](#custom-simulation)

## Getting Started 

To begin, download the source code, navigate to the `version_2` folder, and compile the executables in one step:

```bash
git clone git@github.com:weria-pezeshkian/FreeDTS.git
cd FreeDTS/version_2
./compile.sh
```
This command sequence will generate three executables:

`DTS`: For running simulations.
`GEN`: For generating triangulated structures.
`CNV`: For converting files between formats.
With these files, you can proceed with the tutorials below. For visualization, **ParaView** or **VMD** is recommended.
  
## Vesicle 

The simplest simulation you can run with FreeDTS is a spherical vesicle. To set this up, you first need to generate a triangulated surface (TS) file in the shape of a tetrahedron. This can be done using the `GEN` binary. binary. The following command will create a tetrahedron TS file in `*.q` format in a box with size of $100\times 100 \times 100$.
```console
$path/GEN -box 100 100 100 -type tetrahedron -N 14 -o topol.q
```
To visualise the created configuration, you can use CNV to generate **ParaView** or **VMD** compatible files as: 
```console
$path/CNV -in topol.q -o conf.vtu
```
or
```console
$path/CNV -in topol.q -o conf.vmd
```
<img src="https://github.com/user-attachments/assets/a58f0978-6485-4894-b67f-086f53f806ed" alt="image" width="300"/>

Next, we add the generated TS file to the topology file and run a normal simulation.

 Next, this file name should be added to a topology file name with top extension (here it is named top.top) as:
```console
echo "topol.q 2" > top.top
```
Next provide the simulation input parameters in a file with `*.dts` extension. This file can be empty by default, which would lead to a simulation using the default variables. However, for this specific tutorial, the content of the input file should be as follows: 

```
Integrator_Type          = MC_Simulation
Set_Steps                = 1 5000000
Temperature              = 1 0
Kappa                    = 10 0 0
VertexArea               = 0 0 0 0
VertexPositionIntegrator = MetropolisAlgorithmOpenMP 1 1 0.05
AlexanderMove            = MetropolisAlgorithmOpenMP 0.2
;so that the volume/area/GC will be printed in the out
VolumeCoupling           = SecondOrder 0 0 0.77
GlobalCurvatureCoupling  = HarmonicPotential 0 0.3
TotalAreaCoupling        = HarmonicPotential 0 0.34
;output managment
VisualizationFormat      = VTUFileFormat VTU_F 1000
NonbinaryTrajectory      = TSI TrajTSI 1000
TimeSeriesData_Period    = 20000
Restart_Period           = 1000
```
Next run a simulation using 
```console
$path/DTS -in input.dts -top top.top
```
Next in the input file, increase the kappa to 100 i.e.,  `Kappa = 100 0 0` and restart the simulations for another 5000 steps using
```console
$path/DTS -in input.dts -top top.top -restart dts.res -e 25000
```
Using **ParaView**, you can visualize the files in the `VTU_F` folder and observe the evolution of the system. Also, `dts-en.xvg` contains information about system energy, volume, total area and total mean curvature.

***
Due to the limited time available during the workshop, we will consider this section of the tutorial as the conclusion. However, there are additional interesting features that you can explore later. For the next tutorial click [here](#framed-membrane). 
***
Next lets create different shape of vesicles.

## Framed membrane 
The simplest simulation that can be performed by FreeDTS is a flat membrane (a fluid elastic surface) in a PBC box. To do this, we have to first generate a flat TS file. This can be done by using `GEN` binary. Using this you can generate a TS file in a q file format using the below command line.
```console
$path/GEN -box 30 30 100 -type flat -o topol.q
```
This command creates a TS file in q file format with a box size of `50*50*100`. Next, this file name should be added to a topology file name with top extension (here it is named top.top),  and we should add the below line in the top file.
```plaintext
topol.q 10 
```
The number in front of the file gives an id to the entire mesh (the value is not important but needs to be unique if multiple files are included). To run a simulation, an input file (with dts extension) is required to define the simulation parameters (see below box and the input file format section). 
```
TimeSeriesData_Period    = 100
Temperature              = 1 0
Kappa                    = 20 0 0
VertexArea               = 0 0 0 0
TotalAreaCoupling        = No HarmonicPotential 1000 0.34
VisualizationFormat      = VTUFileFormat VTU_F 1000
NonbinaryTrajectory      = TSI TrajTSI 1000
Restart_Period           = 1000
```





## Proteins 



## Custom simulation 




