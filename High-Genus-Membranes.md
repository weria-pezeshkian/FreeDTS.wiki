# High Genus Membranes
## Introduction
On this page we provide detailed tutorials for simulating High Genus Membranes with FreeDTS, specifically to reproduce results to understand the bimodal mechanical response of membrane necks (Geiger and Pezeshkian, 2025).
We will guide you through setting up a high-genus system as whole stomatocytic vesicle and in periodic boundary conditions (PBC) in [Part1](#part1). Based on these simulations you will then be able to simulate systems under internal pressure, using a core bead in [Part2](#part2) as well as systems in PBC under lateral tension in [Part3](#part3).
Lastly, you may have a look at further options to explore such systems in [Part4](#part4) and we provide you with initial files to start all kinds of simulations or skip steps [here.](https://github.com/weria-pezeshkian/FreeDTS/tree/master/version_2/Files/HighGenusMembranes) 

## Part1
### Preparing High Genus Systems
### Part1.1: High Genus Stomatocytes
To simulate a high genus whole vesicle system we need to chose a genus>17 so that will adopt a stomatocytic shape naturally. We use "Stomatocyte" as a general term here, not only referring to a genus=0 shape as in red blood cells (typical use) but also to shapes like the one of the nuclear envelope, which has a high-genus surface that can be described as two quasi-spherical membranes connected by multiple membrane necks.
To setup such system we use the GEN property of FreeDTS to create a closed cuboid surface with 21 necks (genus=20) with the command:
```console
$path/GEN -box 100 100 100 -type high_gen -g 21 -N 30 -o gen20.q
``` 
We now need to relax and equilibrate this membrane mesh. To do so we need an input file defining the paramemeters for the simulation. It should contain:
``` 
Integrator_Type = MC_Simulation
Min_Max_Lenghts = 1 3
MinfaceAngle = -0.5
Temperature = 1 0
Box_Centering_F = 0
Set_Steps = 1 20000000
EnergyMethod = FreeDTS1.0_FF
Kappa = 10  0 0
Edge_Parameters = 5 0 0
VertexArea = 0 0.7 0 0
TimeSeriesData_Period = 100
VertexPositionIntegrator = MetropolisAlgorithmOpenMP 1 1 0.05
VolumeCoupling = SecondOrder 0  0.0  0.0
AlexanderMove = MetropolisAlgorithmOpenMP 1
VisualizationFormat = VTUFileFormat VTU_F 2000
NonbinaryTrajectory = TSI TrajTSI 2000
Restart_Period = 1000
``` 
You can also find this file [here](https://github.com/weria-pezeshkian/FreeDTS/tree/master/version_2/Files/HighGenusMembranes) as "input_relaxG20.dts". As you can see we do not need to use a volume constraint here (we have set the coupling constant to 0). You can now start the simulation:
```console
$path/DTS -in input_relaxG20.dts -top gen20.q
``` 
Please check your energy output files (dts-en.xvg) afterwards to see whether your system has equilibrated within the 20.000.000 steps or whether a longer simulation is needed. The last simulation output provides you with a genus-20-stomatocyte with which you can proceed in [Part2](#part2). You should see be able to see the following development of your system, using a visualization software such as paraview:
INCLUDE IMAGE OF DEVELOPMENT from SI

### Part1.2: A neck in PBC

To uncover more details one may want to isolate one neck from the whole stomatocyte. To do so, we can simulate a neck embedded in two quasi-flat membrane segments in PBC. To setup such system we use the GEN property of FreeDTS to create an opensided cuboid surface with 1 neck in PBC with the command:
```console
$path/GEN -box -box 30 30 30 -type high_genpbc -g 1 -N 20 -o gen1_PBC.q
``` 
We now need to relax and equilibrate this membrane mesh. To do so we need an input file defining the paramemeters for the simulation. It should contain:
``` 
Integrator_Type = MC_Simulation
Min_Max_Lenghts = 1 3
MinfaceAngle = -0.5
Temperature = 1 0
Box_Centering_F = 0
Set_Steps = 1 20000000
EnergyMethod = FreeDTS1.0_FF
Kappa = 10  0 0
Edge_Parameters = 5 0 0
VertexArea = 0 0.7 0 0
TimeSeriesData_Period = 100
VertexPositionIntegrator = MetropolisAlgorithmOpenMP 1 1 0.05
AlexanderMove = MetropolisAlgorithmOpenMP 1
Dynamic_Box = IsotropicFrameTensionOpenMP  1 0 XY
VisualizationFormat = VTUFileFormat VTU_F 2000
NonbinaryTrajectory = TSI TrajTSI 2000
Restart_Period = 1000
``` 
You can also find this file [here](https://github.com/weria-pezeshkian/FreeDTS/tree/master/version_2/Files/HighGenusMembranes) as "input_relaxG1PBC.dts". Here we use a frame tension of $\tau=0[kT/l_{DTS}^2]$ to ensure that the membrane neck can relax in a tensionfree setup. You can now start the simulation:
```console
$path/DTS -in input_relaxG1PBC.dts -top gen1_PBC.q
``` 
Please check your energy output files (dts-en.xvg) afterwards to see whether your system has equilibrated within the 20.000.000 steps or whether a longer simulation is needed. The last simulation output provides you with a relaxed neck with which you can proceed in [Part3](#part3). You should see be able to see the following development of your system, using a visualization software such as paraview:
INCLUDE IMAGE OF DEVELOPMENT from SI

## Part2
Core bead simulations: Stomatocyte necks under internal pressure
How to do expanding core bead simulations. Which frames to chose for constant core bead equilibrations. How to add proteins. How to analyze neck diameters and membrane distance. Files to upload: 
- gen 20 relaxed, input etc
- frames for constant core bead simulations
- maybe: the sets of each 50 frames for analysis of diameters? Or is this too much data?
- jupyter notebooks for diameter analysis
- figures for illustration/ what results should look like
## Part3
Lateral tension in PBC: Two-state response of one neck to stretching
### Part 3.1: Frame tension simulations
How to set up these simulations. Files to upload:
- gen1 relaxed, input etc
- set up of an array of simulations
- maybe last TSI&VTU of all relevant tensions?
### Part 3.2: Constant projected area simulations
How to set up these simulations. Files to upload:
- frames for gen1 over range of Ap
- set up of these arrays of simulations
- jupyter/python files for analysis of bending energy and neck diameters
- code for plotting the results
## Part4
Multiple necks in PBC, theory systems
How to set up these simulations. Files to upload:
- frames for gen2,4,6 over range of Ap
- set up of these arrays of simulations
- jupyter/python files for analysis of bending energy
- code for plotting the results

- files to upload: theory files

## Part5: Protein Addition to the Neck
- different setups under tension
- for these: how to analyse pore diameters: the last 50 frames + analysis code
- frames for gen1 + proteins of 3% and 5% over projected area
- jupyter/python files for analysis of bending energy and neck diameters