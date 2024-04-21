# T3: Proteins

In this tutorial, we want to make a flat membrane covered by 20% curvature inducing proteins. 

**Inclusions:** Proteins are modeled as inclusions. The type and the model parameters of the corresponding inclusion must be defined in the input file (*.dts file). Below is an example of defining two inclusion types in the input files.

```
INCLUSION
Define 2 Inclusions
SRotation Type   K   KG  KP  KL  C0  C0P C0L
0      Pro1   10  0   0   0   0.4  0   0
0      Pro2   20  0   0   0   -0.4  0   0
```

**Interactions:** Inclusion-inclusion interactions are also defined in the input file. For interaction type 1 (the tested version) $$E_{ij}?-A+B\cos(N\Theta)$$, it will be as:

```
Inclusion-Inclusion-Int
i    j    ftype   N     A     B
```

In this dts file, this will be defined as below. Please note: this section MUST always be the last section of the input file (*.dts file). 

Inclusion-Inclusion-Int
1    1    1   2     2     0.0
1    2    1   2     0     0.0
2    2    1   2     2     0.0


**Defining inclusions:** The number of the inclusions in a simulation can be defined in two different ways. If the simulation starts from a q file, a random distribution of inclusions must be defined in the input file. 

```
GenerateInclusions
Selection_Type Random
TypeID     1     2     3    
Density    0.3   0.1     0
```

However, if the simulation started from a tsi file, inclusions will be read from the inclusion section of this file. 

In this first step of the tutorial, we will generate the inclusions from an input file and force them to cluster to enhance the aggregation of the inclusions (to accelerate the process). For this, we will turn off the vertex, edge flip and box change moves. 

```
MC_Moves                        = 0 0 1
```

Next, we use the last frame (tsi file) of the previous simulation to start a new simulation with all the required moves.
