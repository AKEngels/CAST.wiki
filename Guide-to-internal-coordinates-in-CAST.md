tl,dr: They are not intuitive, use only after you are sure you understood the complicated relationships between them.

First of, notice that CAST has an internal indexation of coordinates which is **different** from the cartesian indexation. "Cartesian" atom "1" might be "internal" atom "5". Consider this picture of ethane. The indices found in the picture are cartesian indices. 

![Picture of ethane](http://i.imgur.com/Mb8Kygd.png)

Now consider this table of the internals in CAST:

| arbitrary index (ai) 	| cartesian index (ci) 	| internal index (ii) 	| bond partner 	| angle partner 	| dihedral partner 	|
|----------------------	|----------------------	|---------------------	|--------------	|---------------	|------------------	|
| 0                    	| 0                    	| 0                   	| 8            	| 9             	| 10               	|
| 1                    	| 3                    	| 2                   	| 0            	| 8             	| 9                	|
| 2                    	| 1                    	| 3                   	| 1            	| 0             	| 8                	|
| 3                    	| 2                    	| 1                   	| 1            	| 0             	| 8                	|
| 4                    	| 7                    	| 5                   	| 1            	| 0             	| 8                	|
| 5                    	| 4                    	| 6                   	| 4            	| 1             	| 0                	|
| 6                    	| 5                    	| 7                   	| 4            	| 1             	| 0                	|
| 7                    	| 6                    	| 4                   	| 4            	| 1             	| 0                	|

CAST starts indexing at atom 0 (notice that here all indices are zero). This atom is a hydrogen and only has one bond partner. This atom is considered next; it is the carbon with ci=3 and ai=1. The internal indices 8,9,10 stand for center-of-mass and rotation, this does need to be of concern here. Do not mistake them for internal coordinates, dont access them as if they were dihedrals or angles.


OK now, how do we find out which atom (in cartesian indices) is bound to the atom with cartesian index 7?

` size_t ii7 = coords.atom(7).a_to_i(); // =4`

` size_t ib7 = coords.atom(ii7).ibond(); // =1`

` size_t cb7 = coords.atom(ib7).i_to_a(); // =3`


Confused? Well Sir, in CAST a **coords::atom object has both internal and cartesian memberfunctions, identifieres and so on. HOWEVER: the internal relations correspond to a whole different atom, since it is accessed through the INTERNAL INDEXATION.** Let's practise again. Say for each dihedral you want to obtain the value of the angle and keep it if no hydrogen is part of the dihedral (it might therefore be considered a backbone dihedral):

`bool all_hydrogen = true,`

`for (auto i : atom(i).bound_internals())`

`{`

`auto aib = atom(i).i_to_a();`

`if (atom(aib).number() != 1) `

`{ `

`do.stuff(); `

`dihedral_we_want_to_keep = coords.intern(i).azimuth().radians();`

`break; `

`}`

`}`



***



Q: What are mains?

A: Consider ethane, each dihedral rotation is "overdefined". Multiple dihedral angles have the same value. Therefore, if you would want to rotate this dihedral, you actually need to change several values since they are identical and describe the same angle. Therefore, use main dihedrals in CAST to change dihedral angles. The internal procedings will take care that all the "underlying" (bare) dihedrals are properly adjusted.
