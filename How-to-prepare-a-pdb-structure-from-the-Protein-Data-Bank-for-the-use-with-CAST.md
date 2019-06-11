Install Pymol. On Ubuntu this is very easy you just have to type ``sudo apt install pymol``. For other operating systems you have to look for yourself how the installation works. Precompiled versions are available at the [official homepage](https://pymol.org/2/) (registration required). The code is freely available on [Github](https://github.com/schrodinger/pymol-open-source). 

Structures from the [Protein Data Bank](https://www.rcsb.org/) most frequently are obtained by X-ray crystallography. Because of this hydrogen atoms are normally not included in the structures as they can't be seen in there. Sometimes for an atom or residue more than one position is possible and both are displaxed in the pdb file. As CAST can't deal with alternate locations and needs hydrogens for its forcefields (and also for the other energy interfaces) all locations except one are deleted for each atom and then hydrogens are added to the structure. All of this can be done by Pymol.

All the commands have to be given into the command line '''inside''' of Pymol. Example: structure [2p7u](https://www.rcsb.org/structure/2p7u)

<pre>
fetch 2p7u             # load structure from protein data bank
remove not (alt ''+A)  # remove all alternate locations except of A
alter all, alt=''      # set alternate locations of all atoms to '' (no alternate location)
save 2p7u.pdb          # save structure without alternate locations to new pdb file
delete all             # close everything 

load 2p7u.pdb          # open file you just created
h_add                  # add hydrogen atoms</pre>

Yes, saving the file, closing it and opening it again is necessary because otherwise the hydrogen atoms are not added correctly.

For some reason in this structure the C-terminal Gly doesn't end with a carboxyl group but with an aldehyde so this is an error we should correct. This is possible by opening the "Builder" by clicking on it, selecting an O atom and replace the aldehyde H by it (it automatically adds an Oh group this way). Normally such things should not happen.

Now save the molecule in xyz format by typing ``save 2p7u.xyz`` in pymol terminal.

This xyz file can now be read in by CAST. If you activate the option ``xyz_atomtypes`` you get atomtypes for all atoms except those of the inhibitor and the Cys to which the inhibitor binds.

# More about Pymol

* [Pymol Wiki](https://pymolwiki.org/index.php/Main_Page)
* [First Steps](https://pymolwiki.org/index.php/Practical_Pymol_for_Beginners)