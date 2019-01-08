...on Windows:

* Clone the git-repository
* Use cmd to enter folder optional_files/
* Run "premake5 vs2017"
* Open freshly build "project/CAST.sln"
* (For enhanced debugging experience, change VS-option "working directory" to "build/"-folder)
* Executable is dropped in directory optional_files/build/

* NOTE: If armadillo/lapack with on x86 architectures causes problems with the precompiled dlls found in /optional_files/, you have to install the redistributable packages from here: https://software.intel.com/en-us/articles/redistributable-libraries-for-intel-c-and-visual-fortran-composer-xe-2013-for-windows (via http://www.fi.muni.cz/~xsvobod2/misc/lapack/)

______________

...on Linux:
* clone git-repository 
* Use cmd to enter folder optional_files/
* Run "/apps/premake5/premake5 gmake"
* Go to sub-directory optional_files/project/ of the git-repository and run "make config=release_x64", "make config=armadillo_release_x64" or "make config=python_release_x64" (for the last one Python2.7 with development tools has to be installed on your system)
* Executable is dropped in directory optional_files/build/
______________

...on (old) ECPC:

* clone git-repository 
* Use cmd to enter folder optional_files/
* Run "/apps/premake5/premake5 gmake"
* Go to sub-directory optional_files/project/ of the git-repository and run "make config=release_x64 CXX=g++-5" or "make config=armadillo_release_x64 CXX=g++-5"
* Executable is dropped in directory optional_files/build/

On nodes 1 to 7 (?) some libraries are missing and can be found in the apps-folder instead. To find them the following line must be added in your submit or your .cshrc file:   
setenv LD_LIBRARY_PATH /apps/lib64:${LD_LIBRARY_PATH} 
(If you use the submit files saved in /apps/CAST/, you don't need to worry about that as the line is already added there.)

The repository is already cloned for public use into the folder /apps/CAST/CAST. To update it just run the bash file update.sh as sudo user. It pulls the repo, runs premake and builds the three configurations "release_x64", "python_release_x64" and "armadillo_release_x64". Furthermore it builds the configuration "testing_x64" and runs it. If tests fail it's is normally a sign that something doesn't work like it's supposed to.

______________

...on SMURF:
* On Windows, clone git-repository (currently premake5 does not run on smurf)
* Use cmd to enter folder optional_files/
* Run "premake5 gmake --mpi"
* On smurf, clone git-repository
* Copy the premake5-generated files "Makefile" and "CAST.make" from the project-folder on windows to the project folder on the linux cluster
* On the linux cluster, go to sub-directory optional_files/project/ of the git-repository and run "make config=armadillo_release_x64 CXX='/apps/mpich/2.1.4.1p1/bin/mpicxx -cxx=/apps/gcc-6.1/bin/g++-6.1 -static-libstdc++ -static-libgcc'"
* Executable is dropped in directory optional_files/build/

Periodically, the premake5 binary should be updated from https://premake.github.io/ . 