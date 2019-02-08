If you add a new interface and want it to be available for the QM/MM methods (QMMM, ONIOM and THREE_LAYER) or you just want to have one of the existing interfaces available in QM/MM, the following conditions must be fulfilled:

* The function _charges()_ must return the atomic charges (mostly mullikan charges or forcefield charge parameters).
* If there are point charges in vector _mm_charges_ (in config-object) they must be included in energy and gradient calculation as external charges. The energy given back must **NOT** include the interaction between the external charges.
* If gradients are calculated the function _get_g_ext_chg()_ must return the gradients on the external charges saved in mm_charges which are due to the electric forces with the QM atoms.

If these conditions are fulfilled you have to add the energy interface in the constructors of the ONIOM and THREE_LAYER interfaces and in the function _qmmm_calc()_ of the QMMM interface. Furthermore you have to add commands to rename or delete files for this interface in the function _qmmm_helpers::save_outputfiles()_ in order to use the subtractive interfaces. If you have to delete files in this function it is probably necessary to delete these files also at the end of every ONIOM or THREE_LAYER calculation (function _qmmm_calc()_ in those two interfaces).

Then you should be able to do QM/MM calculations with the interface.