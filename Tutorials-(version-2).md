Tutorials for version 2
# Standard Applications 
## T1: Framed membrane 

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


## T2: Vesicle 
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



## T3: Proteins 



## T4: In house development 




