**Generate (GEN)**


**GEN** bindery allows you to create triangulated surface files with different topologies in two different file formats, “q” or “tsi”. Three options exist, flat bilayer periodic in x and y directions, cylinder periodic in the x-direction and a closed sphere. To see all the options, execute `$path/GEN -h`
Some example:
To generate flat bilayers\, 

`$path/GEN -box 50 50 30 -type flat -o topol.q`


Generating closed membranes 


`$PATH/GEN -box 50 50 50 -type tetrahedron -N 20 -o topol.q`


Note: You can force this structure to become sphere by using Ellipspoidalshell command and a short simulation.

`CoupleToRigidWalls = on EllipsoidalShell 10000 10 10 10 0.01`