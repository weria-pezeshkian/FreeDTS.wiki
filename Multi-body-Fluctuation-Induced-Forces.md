Created by Adrià Bravo Vidal

# Introduction

On this page, we provide the simulation scheme used in the work "Multi-body fluctuation-induced forces between membrane proteins: Insights from mesoscale simulations" by Adrià Bravo Vidal and Weria Pezeshkian (https://doi.org/10.1101/2025.09.12.675822). Note that data appearing in the plots of this work can be found in [10.5281/zenodo.20365837](https://doi.org/10.5281/zenodo.20365837). 

The simulation scheme consists on three steps:
1. Generating the desired initial membrane shape configuration and equilibrating it.
2. Randomly placing inclusions on it with desired features and running simulations again.
3. Analyzing simulations. (Under construction)

In the following, we will guide you through these three steps.

### 1. Generating initial membrane configurations 

In this work, we used two different membrane shapes, a membrane patch subject to periodic boundary conditions in the XY directions and a membrane with spherical shape. First, we generate equilibrated configurations of any of these shapes in absence of inclusions. In order to generate a dynamically triangulated surface (DTS) in any of these shapes and equilibrating them under any desired constraints, we refer you to the following [tutorial](https://github.com/weria-pezeshkian/FreeDTS/wiki/FreeDTS-Tutorials-version-2-(2025)) and [user manual](https://github.com/weria-pezeshkian/FreeDTS/wiki/User-Manual-for-version-2).

### 2. Adding inclusions and running production simulation 

After equilibration of the membrane has been reached under a desired constraint and shape, we can now proceed to randomly place inclusions in the surface with chosen features and run the simulations again. First, take the last frame that you generated in your last run and use it as the topology file for the next simulation you will launch. Second, your `input.dts` file must be modified to include the following lines at the end:

```
INCLUSION
Define 2 Inclusions
SRotation Type   K    KG  KP  KL  C0    C0P C0L  lambda   lkg   lkn    cn0
0      Pro1      x    y   0   0   z    0   0 0 0 0 0   
GenerateInclusions
Selection_Type Random
TypeID     1         
Density    rho    
```

In here, the first 4 lines define the inclusion-membrane interaction energy. x, y and z corresponds to $\kappa + \Delta\kappa, \Delta\kappa_g$ and $c_o$, respectively, which are defined in the referenced manuscript. $\rho$ refers to the surface coverage (e.g. $\rho=N_i/N_{\nu}$ where $N_i$ is the number of inclusions and $N_{\nu}$ is the number of vertices). The last 4 lines are in charge of randomly placing $N_i$ inclusions on $N_{\nu}$ vertices at the beginning of the run. 

You can now execute the production run with the new input and topology file!
Make sure to include enough Monte Carlo steps and replicates to obtain good sampling of the system (see section II.E in the manuscript to see the number of replicas and Monte Calor steps we used).

### 3. Analyzing the simulations

When the simulations have run for enough MC steps to obtain good sampling, we are in condition to perform analysis of the data and extract relevant quantities. To do so, we use an analysis code build in C++ and with similar structure as the source code from FreeDTS and that can be downloaded [here](). To use it, simply compile it using `./compile_ana.sh`, which will generate an executable `ANA` that can be run by setting

```
$path/ANA -in input.dts -ana input.ana
``` 



This program reads `.tsi` files from a `TrajTSI` folder.