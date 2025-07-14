# High Genus Membranes
## Introduction
On this page we provide detailed tutorials for simulating High Genus Membranes with FreeDTS, specifically to reproduce results to understand the bimodal mechanical response of membrane necks (Geiger and Pezeshkian, 2025).
We will guide you through setting up a high-genus system as whole stomatocytic vesicle and in periodic boundary conditions (PBC) in [Part1](#part1). Based on these simulations you will then be able to simulate systems under internal pressure, using a core bead in [Part2](#part2) as well as systems in PBC under lateral tension in [Part3](#part3).
Lastly, you may have a look at further options to explore such systems in [Part4](#part4) and we provide you with initial files to start all kinds of simulations or skip steps [here.](https://github.com/weria-pezeshkian/FreeDTS/tree/master/version_2/Files/HighGenusMembranes) 



- files to upload: theory files
## Part1
Preparing High Genus Systems
For whole stomatocytes and in PBC: how to get the relaxed topologies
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
## Part4: Multiple necks in PBC
How to set up these simulations. Files to upload:
- frames for gen2,4,6 over range of Ap
- set up of these arrays of simulations
- jupyter/python files for analysis of bending energy
- code for plotting the results
## Part5: Protein Addition to the Neck
- different setups under tension
- for these: how to analyse pore diameters: the last 50 frames + analysis code
- frames for gen1 + proteins of 3% and 5% over projected area
- jupyter/python files for analysis of bending energy and neck diameters