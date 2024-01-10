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

