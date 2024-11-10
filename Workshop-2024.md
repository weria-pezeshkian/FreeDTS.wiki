# Advances in Molecular Modelling Workshop 2024
Welcome to the FreeDTS Tutorial section of the Advances in Molecular Modeling Workshop 2024! This guide is here to introduce you to FreeDTS Version 2 and show you how to simulate membranes at the mesoscale. In a series of tutorials, you’ll progressively learn to set up, run, and analyze FreeDTS simulations, beginning with basic examples and advancing to more complex scenarios. The final tutorial even covers modifying the FreeDTS source code for custom simulation needs.
## List of the Tutorials
- [Vesicle](#vesicle)
- [Framed membrane](#framed-membrane)
- [Proteins](#proteins)
- [Custom simulation](#custom-simulation)
## Vesicle 

The simplest simulation that can be performed by FreeDTS is a spherical vesicle. To do this, we have to first generate a flat TS file. This can be done by using `GEN` binary. Using this you can generate a TS file in a q file format using the below command line.
```console
$path/GEN -box 30 30 100 -type flat -o topol.q
```
This command creates a TS file in q file format with a box size of `50*50*100`. Next, this file name should be added to a topology file name with top extension (here it is named top.top),  and we should add the below line in the top file.
```plaintext
topol.q 10 
```

```
EnergyMethod             = FreeDTS1.0_FF
Integrator_Type          = MC_Simulation
Min_Max_Lenghts          = 1 3
MinfaceAngle             = -0.5
TimeSeriesData_Period    = 1
Temperature              = 1 0
Box_Centering_F          = 0
Kappa                    = 20 0 0
Edge_Parameters          = 0 0 0
VertexArea               = 0 0 0 0
VertexPositionIntegrator = MetropolisAlgorithm 1 1 0.05
AlexanderMove            = MetropolisAlgorithm 0.2
InclusionPoseIntegrator  = MetropolisAlgorithm 1 1
VolumeCoupling           = SecondOrder 0.0 10000 0.77
GlobalCurvatureCoupling  = No HarmonicPotential 180 0.3
TotalAreaCoupling        = No HarmonicPotential 1000 0.34
VisualizationFormat      = VTUFileFormat VTU_F 1000
NonbinaryTrajectory      = TSI TrajTSI 1000
Restart_Period           = 1000
```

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




