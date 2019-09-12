In this tutorial you will learn how to perform a Free Energy Perturbation (FEP) calculation in CAST and how to deal with the different options for this task.

# Content



# First example: Zero-Transformation

For the sake of demonstration we will first calculate the free energy for a transformation from ethane to ethane, so the free energy should be zero.

Files needed for this example:

* structure file: [ethan_FEP.arc](https://github.com/AKEngels/CAST/blob/devel/optional_files/example_structurefiles/ethan_FEP.arc)
* forcefield parameter file: oplsaa.prm (download from [tinker homepage](https://dasher.wustl.edu/tinker/distribution/params/))
* CAST inputfile: CAST.txt

First take a look at the structure file. It looks like this:

```
13   (oplsaa.prm param.)
  1  C    -1.022410    1.992230    0.125010      77  2   6   7   8  12  13
  2  C     0.259490    1.183960    0.016170      77  1   3   4   5  IN
  3  H     0.267580    0.359880    0.736780      82  2  IN
  4  H     1.127190    1.820060    0.217110      82  2  IN
  5  H     0.372470    0.763140   -0.988080      82  2  IN
  6  C    -2.251410    1.127300   -0.098230      77  1   9  10  11  OUT
  7  H    -1.006100    2.801940   -0.613070      82  1
  8  H    -1.078980    2.455910    1.115950      82  1
  9  H    -2.225100    0.653100   -1.084410      82  6  OUT
 10  H    -3.159380    1.735350   -0.036950      82  6  OUT
 11  H    -2.318590    0.340110    0.659750      82  6  OUT
 12  H     0.259490    1.183960    0.016170      82  1  OUT
 13  H    -2.251410    1.127300   -0.098230      82  1  IN
```

You see that it contains more atoms than a "normal" ethane molecule (that would be 8 whereas we have 13 here). Some of the atoms are marked with "IN" or "OUT". Those are the atoms that appear (IN) or disappear (OUT) during the simulation. In this case a methyl group (consisting of atoms 6, 9. 10, and 11) disappears and is replaced by H atom 13 while H atom 12 is replaced by a methyl group formed by atoms 2 to 5.

This is your CAST.txt file:

```
#### GENERAL INFORMATION ####
verbosity              3                   
name                   ethan_FEP.arc      
outname                output              
inputtype              TINKER             

#### TASK ####
task                   FEP                 

#### OPTIONS FOR ENERGY INTERFACE ###
interface              OPLSAA              
paramfile              oplsaa.prm         

cutoff                 12.0               
switchdist             10.0               

#### OPTIONS FOR MD ####
MDsteps                1000               
MDintegrator           0                  
MDheat                 0    300           
MDtimestep             0.001              
MDtrack                1                  
MDsnap                 10                 

#### OPTIONS FOR FEP TASK ####
FEPlambda      1.0
FEPdlambda     0.1
FEPvdwcouple   0.8
FEPeleccouple  0.2
FEPvshift      0.5
FEPcshift      0.1
FEPequil       20000
FEPsteps       50000
FEPfreq        1000
```

The options for general stuff and MD simulations are already explained in the [MD tutorial](https://github.com/AKEngels/CAST/wiki/MD-Tutorial) so only the FEP options will be described here:

The transformation is done stepwise in a number of windows that differ in their value lambda which normally goes from 0 (educt) to 1 (product). If you don't want to go until the product you can change the value for **FEPlambda** to a value smaller than 1 (normally you don't do this). The value **FEPdlambda** defines the size of the window. In this case it is 0.1 so you have 10 windows.

**FEPvdwcouple**, **FEPeleccouple**, **FEPvshift** and **FEPcshift** are parameters for softcore-potentials that are used in order to avoid numerical instabilities (details see manual and literature). **FEPvshift** and **FEPcshift** control the strength of the softcore-potential. **FEPvdwcouple** and **FEPeleccouple** are there because the contributions by Van der Waals-interactions and electrostatic interactions are scaled independently.
**FEPvdwcouple** is the lambda value where the vdw-interactions for appearing atoms reach their maximum, **FEPeleccouple** is the lambda value where the coulomb-interactions to appearing atoms start. The interactions for disappearing atoms are scaled down in a similar way.

The calculation consists of one initialization run whose length is determined by **MDsteps** (1000) and a number of windows (see above). In each of these windows an equilibration is done whose length in determined by **FEPequil** (20000) and after that the production with length **FEPsteps** (50000). During the production run all the conformations are saved to calculate the free energy of each window. **FEPfreq** controls the output frequency of *alchemical.txt* and does not affect the calculation.

Now we can start the calculation...











Date: 17 Jun 2019