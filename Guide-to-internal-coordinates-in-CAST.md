tl,dr: They are not intuitive, use only after you are sure you understood the complicated relationships between them.

First of, notice that CAST has an internal indexation of coordinates which is **different** from the cartesian indexation. "Cartesian" atom "1" might be "internal" atom "5". Consider this picture of ethane. The indices found in the picture are cartesian indices. 

![Picture of ethane](http://i.imgur.com/Mb8Kygd.png)

Now consider this table of the internals in CAST: 

| cartesian index (ci) 	| internal index (ii) 	| bond partner 	| angle partner 	| dihedral partner 	|
|----------------------	|---------------------	|--------------	|---------------	|------------------	|
| 0                    	| 0                   	| 8            	| 9             	| 10               	|
| 1                    	| 2                   	| 1            	| 0             	| 8                	|
| 2                    	| 3                   	| 1            	| 0             	| 8                	|
| 3                    	| 1                   	| 0            	| 8             	| 9                	|
| 4                    	| 5                   	| 4            	| 1             	| 0                	|
| 5                    	| 6                   	| 4            	| 1             	| 0                	|
| 6                    	| 7                   	| 4            	| 1             	| 0                	|
| 7                    	| 4                   	| 1            	| 0             	| 8                	|

CAST starts indexing at atom 0 (notice that here all indices are zero). This atom is a hydrogen and only has one bond partner. This atom is considered next; it is the carbon with ci=3 and ai=1. The internal indices 8,9,10 stand for center-of-mass and rotation, this does need to be of concern here. Do not mistake them for internal coordinates, dont access them as if they were dihedrals or angles.


OK now, how do we find out which atom (in cartesian indices) is bound to the atom with cartesian index 7?

```C++
size_t ii7 = coords.atoms(7).a_to_i();   // =4
size_t ib7 = coords.atoms(ii7).ibond();  // =1
size_t cb7 = coords.atoms(ib7).i_to_a(); // =3
```

Confused? Well Sir, in CAST a **coords::atom object has both internal and cartesian memberfunctions, identifieres and so on. HOWEVER: the internal relations correspond to a whole different atom, since it is accessed through the INTERNAL INDEXATION.** Let's practise again. Say for each dihedral you want to obtain the value of the angle and keep it if no hydrogen is part of the dihedral (it might therefore be considered a backbone dihedral):

```C++
      for (auto i=0; i< coords.atoms().size(); ++i)  // loop over all atoms (internal indices)
      {
        auto aib = coords.atoms(i).i_to_a();    // convert to cartesian index

        auto id = coords.atoms(i).idihedral();  // get dihedral atom (internal index)
        if (id < coords.atoms().size())         // check if dihedral is real atom, not ghost atom
        {
          auto ad = coords.atoms(id).i_to_a();    // get cartesian index of dihedral atom

          // get cartesian indices of middle atoms of dihedral
          auto ab = coords.atoms(coords.atoms(i).ibond()).i_to_a();  // bond atom
          auto aa = coords.atoms(coords.atoms(i).iangle()).i_to_a(); // angle atom

          if (coords.atoms(aib).number() != 1 && coords.atoms(ab).number() != 1 &&
            coords.atoms(aa).number() != 1 && coords.atoms(ad).number() != 1)         // atom is not hydrogen
          {
            auto dihedral_we_want_to_keep = coords.intern(i).azimuth(); // value of dihedral angle
            std::cout <<"backbone dihedral between atoms "<<aib<<" , "<<ab<<" , "<<aa<<" and "<<ad<<" is "<< dihedral_we_want_to_keep << "\n";
          }
        }
      }
```
Of course when applied on ethane we don't get any output here as we don't have any backbone dihedrals here. But you may try it on butane or on butanole, then you have one or two main dihedrals.


***



Q: What are mains?

A: Consider ethane, each dihedral rotation is "overdefined". Multiple dihedral angles have the same value. Therefore, if you would want to rotate this dihedral, you actually need to change several values since they are identical and describe the same angle. Therefore, use main dihedrals in CAST to change dihedral angles. The internal procedings will take care that all the "underlying" (bare) dihedrals are properly adjusted.

***

# Creation of internal coordinates

The creation of internal indices and coordinates takes place in function ``refine_internals()`` in file ``coords_atoms.cc``. It calls the functions ``get_relatives()`` and ``append_atoms()`` which are also important for this.

In order to see how the z-matrix is created let's look at an example. The following is a tinkerfile for a system consisting of an ethane molecule and a water molecule:

```
11        (charmm22.prm Parameter)
     1  H     8.147952   -1.583782   -3.321000     1     4
     2  H     9.086855   -3.054936   -3.829940     1     4
     3  H     7.574121   -2.549369   -4.705345     1     4
     4  C     8.071103   -2.620014   -3.714228    26     1     2     3     8
     5  H     6.871486   -4.375160   -3.086501     1     8
     6  H     6.162287   -2.808674   -2.709798     1     8
     7  H     7.547320   -3.311831   -1.732754     1     8
     8  C     7.133741   -3.345059   -2.763358    26     4     5     6     7 
     9  O     4.92928    -5.47050    -4.43482    101    10    11
    10  H     5.89928    -5.47050    -4.43482     88     9
    11  H     4.60595    -4.79589    -5.05229     88     9
```

![Picture of ethane and water](https://i.imgur.com/EmnF9Og.png)

So we go into the loop in function ``refine_internals()`` and start with i=0 which stands for the cartesian atom index 0 which means the H atom 1 in our tinkerfile (Remember that tinker starts counting with 1 whereas CAST starts with 0!). As the variable ``current_internal`` (which stands for the internal index) is also 0 this atom gets rooted and j ist set to numberOfAtoms, i.e. to 11. Now we go into the function ``get_relatives()``. 

This function is determining which atoms (in internal indices) should be used for description of the internal coordinates of the current atom i. As the current atom i is a root atom its internal coordinates are not described relative to other atoms but relative to the coordinate system, so those "relative atoms" get the indices 11, 12 and 13 which are outside of the scope of the inputstructure. Later those ghost atoms will get coordinates which make it possible to exactly determine the position and rotation of the molecule (function ``rel_xyz()``) but this is not relevant now. 

After those relative atoms are set the function ``get_relatives()`` is left. After that the cartesian and the internal index of the current atom are set and the index 0 is marked as ``done``. Then the function ``append_atoms()`` is called. This function now loops over all atoms that are bound to the current atom. 

In our case this is just the C atom with cartesian index 3. This is now our next internal atom so the internal index of it is set to 1. Furthermore the ``get_relatives()`` function is called. In it the atom that defines the bonding internal coordinate is set to the atom whose bonding partners we were looping over, so in our case the atom 0. Relative angle and dihedral atom are set to the bonding and angle atom of this atom, i.e. to 11 and 12.  

Now we are again in ``append_atoms()`` which now loops over all atoms bound to our current atom (C). The next atom which is bound to this is H atom 1 (cartesian index) which now gets internal index 2. Then in function ``get_relatives()`` its internal bonding partner is set to 1 (this is the C atom from which it was called) and its angle and dihedral partners are set to 0 and 11 respectively (bonding and angle atom of the C atom). As the H atom doesn't have any more bonding partners we continue the loop over the bonding partners of C so our next atom is H2 (cartesian) which gets internal index 3 and relative atoms 1, 0 and 14 (same procedure as before). The only remaining bonding partner of the C now is the other C atom (cartesian index 7) which gets internal index 4. Its relatives are again set to 1, 0 and 14 as we are still in the bonding partners of atom with internal index 1.

Now we are looping over the bonding partners of the second C atom. The first of them is H atom with cartesian index 4 which gets internal index 5. Its bond relative is set to 4 (bonding C atom wich cartesian index 7) and its angle and dihedral relative to 1 and 0 (bonding and angle atom of C atom). The same is done for H atoms 5 (internal index 6) and 6 (internal index 7) which both also get the relatives 4, 1 and 0. After that the looping over the bonding partners comes to an end as we have done the whole first molecule (ethane).

So we are back in our main loop in function ``refine_internals()``. The first atom that is not ``done`` yet is atom with cartesian index 8, i.e. the O atom of the water molecule which now gets internal index 8. I don't know exactly what the stuff with ``connect_it`` and ``decouple_internals`` does but obviously we don't find a connection and we don't decouple internals so j is calculated by ``current_internal - 1u`` which means it is 7 so it corresponds to the H atom with cartesian index 6. With this result we go into the function ``get_relatives()`` where the bonding atom of the O is set to 7 (j) and the angle and dihedral atoms of it are set to 4 and 1 (bonding and angle atom of 7). 

After that we are again in function ``append_atoms()`` where we loop over the bonding partners of the O atom which are the two H atoms of the water molecule. They both get atom 8 (the O atom) as bonding relative and 7 and 4 as angle and dihedral relative because those are the bond and angle relative of the O atom.

So now we have finished the construction of the internal coordinates and get the following z-matrix (numbers starting with 0, some ghost atoms are not printed):
```
int.      cart.     atom
1         1         H
2         4         C            1       bnd1
3         2         H            2       bnd2         1       ang2
4         3         H            2       bnd3         1       ang3        12       dih3
5         8         C            2       bnd4         1       ang4        12       dih4
6         5         H            5       bnd5         2       ang5         1       dih5
7         6         H            5       bnd6         2       ang6         1       dih6
8         7         H            5       bnd7         2       ang7         1       dih7
9         9         O            8       bnd8         5       ang8         2       dih8
10        10        H            9       bnd9         8       ang9         5       dih9
11        11        H            9       bnd10        8       ang10        5       dih10
```
