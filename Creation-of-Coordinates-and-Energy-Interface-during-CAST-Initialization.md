As in CAST the Coordinates class contains a pointer to the energy interface and the energy interface contains a pointer to the Coordinates object the creation of these two objects is somehow entangled. What happens during the initialization of CAST is the following:

* The ``read()`` function for the input format (normally tinker) is called.
* In this function first an empty Coordinates object is created.
* In the default constructor of the Coordinates class an energy interface is created from the current (empty) Coordinates object and the information in ``Config::get().general.energy_interface``, so the constructor of the given interface is called here.
* After that, back in the ``read()`` function the atoms and positions are read from the structure file. 
* Then the member function ``init_swap_in()`` of the Coordinates object is called which fills the atoms and positions into the Coordinates object.
* Furthermore the ``update()`` function of the energy interface is called during ``init_swap_in()``. 
* This is what the ``update()`` function does (in this place, it might do different stuff when called later with argument ``skip_topolgy = true``):
  * For the ACO interface it refines the parameters, i. e. it choses only those from the parameter file that are needed for the current structure.
  * For the QM/MM interfaces it calles the constructor again as important stuff is done in the initializer list. The reason to do this stuff in the initializer list is that several Coordinates objects are created for the subsystems and they have to be filled in the very beginning, otherwise the program would go into an eternal circle of creating empty Coordinates objects and interfaces. Getting parameters and so on is done in the update() function.
  * For interfaces to external programs this function is empty.
* Finally the ``read()`` function returns the created Coordinates object.