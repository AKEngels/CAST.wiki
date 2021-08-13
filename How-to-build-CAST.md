## Windows

Prerequisites:

- Git, e.g. [Git for Windows](https://gitforwindows.org/)
- [Premake5](https://premake.github.io/) (yes, the alpha version) or CMake (bundled with Visual Studio)
- [Visual Studio](https://visualstudio.microsoft.com/de/downloads/)

Installation:

- open Git CMD, go into the folder where you want to download the CAST folder
- clone the repository by typing ``git clone https://github.com/AKEngels/CAST.git``
- enter the folder containing the repository typing ``cd PathToRepository\CAST``
- type ``git submodule update --init --recursive`` to get the submodules Eigen, Alglib, Boost, Googletest and OPT++
- Sometimes, you have to run ``git submodule sync`` before the previous command to make things work. This is due to the way the matrix library eigen is hosted, it is not up to us.
- type ``cd submodules\boost`` to go into boost folder
- build boost by typing first ``bootstrap.bat``, then ``.\b2 headers``
- go back to main CAST folder by typing ``cd ..`` twice

From here, the procedure depends on the build system:
### Premake
- type ``cd optional_files`` to go into that folder
- copy the ``premake5.exe`` into this folder (or add the folder where this exe is to the path variable)
- type ``premake5 vs2019`` to create a visual studio project
- in Windows Explorer go into folder ``optional_files/project`` and double click on ``CAST.sln`` to open CAST in Visual Studio
- choose configuration "Release" and your system architecture (probably "x64"), then compile CAST (in German version of Visual Studio: Erstellen -> CAST erstellen)
- the program is called ``CAST_win_x64_release.exe`` and dropped into folder ``optional_files/build``

### CMake
- Open the `CMakeLists.txt` in Visual Studio and follow the instructions.
- For further information on configuring CMake builds, please refer to the [relevant Visual Studio documentation](https://docs.microsoft.com/en-us/cpp/build/customize-cmake-settings?view=msvc-160).
- The executable is called `CAST.exe` and dropped in the folder `out/build/<build configuration>`
- For information on launch settings please refer to the [launch.vs.json schema reference](https://docs.microsoft.com/en-us/cpp/build/launch-vs-schema-reference-cpp?view=msvc-160).

## Linux

Prerequisites:

- Git (normally already installed)
- [Premake5](https://premake.github.io/) (yes, the alpha version) or CMake 3.15+
- g++ compiler (normally already installed)
- `make` (normally already installed). With CMake, alternatives such as [Ninja](https://ninja-build.org/) can be used.

Installation:

- open terminal, go into the folder where you want to download the CAST folder
- clone the repository by typing ``git clone https://github.com/AKEngels/CAST.git``
- go into CAST folder by typing ``cd CAST``
- type ``git submodule update --init --recursive`` to get the submodules Eigen, Alglib, Boost, Googletest and OPT++
- Sometimes, you have to run ``git submodule sync`` before the previous command to make things work. This is due to the way the matrix library eigen is hosted, it is not up to us.
- type ``cd submodules/boost`` to go into boost folder
- build boost by typing first ``./bootstrap.sh``, then ``./b2 headers``

From here, the procedure depends on the build system:
### Premake
- type ``cd ../../optional_files`` to go into that folder
- type ``premake5 gmake`` to create a makefile (for this premake needs to be in your path environment variable)
- type ``cd project`` to enter project folder
- type ``make config=release_x64`` to compile CAST
- the program is called ``CAST_win_x64_release`` and dropped into folder ``optional_files/build``

#### Different configurations

Besides the release configuration there are also a few others:

- The debug configuration is for debugging purposes. It is only recommended to use this if you want to develop in CAST.
- The configurations which start with `armadillo_` include the [Armadillo C++ linear algebra library]( http://arma.sourceforge.net/ ) which will speed up matrix operations considerably. This enhances the performance of the tasks ENTROPY and PCA specifically. To enable armadillo, compile CAST with the flag `USE_ARMADILLO` enabled. You (yes, you yourself) will have to make sure that the necessary include-files are included and the lapack / blas linear algebra libraries are found by the compiler. You might get some clues from the Makefile which is found in the optional_files/project/ folder. While CAST officially supports Armadillo and you should report bugs occuring in these routines, we are afraid we cannot offer support on how to compile CAST with external dependencies enabled. But don't worry, it is not complicated! On the [Armadillo webpage](http://arma.sourceforge.net/ ) comprehensive information on how to compile programs with Armadillo may be found.  Good luck :)
- The configurations that start with `python_` include python functions by the Python API. When this is enabled the plotting features for tasks MD and FEP are activated. Furthermore the energy interface to DFTBaby is implemented with the python API so this interface is only available in these configurations. In order to be able to use it Python 2.7 with all necessary modules has to be installed on your machine. Information which modules that are can be found in the manual. If you have a 32 bit version of python installed you can only compile CAST in 32 bit mode, if you have python 64 bit you can only CAST in 64 bit mode. 
- Configurations starting with `opt++_` include the [OPT++ library](https://software.sandia.gov/opt++/) so that you can use optimizers from this library for local optimizations. In order to use this configuration you have to compile OPT++ after getting the submodules and before running premake. On Linux the commands to compile them are the following, on Windows nobody knows:
  ```
  cd submodules/optpp
  ./configure prefix=/path/to/CAST/submodules/optpp/build
  make
  make install
  cd ../..
  ```
- Configurations that include `testing` are testing configurations so they can't be used to run calculations but only run the tests. In order to run the tests just compile this configuration and then use a terminal to go into the build-folder where you run the program ``CAST_win_x64_testing``. If everything in the output is green all is fine. **Attention!** Tests do not work if there is a CAST inputfile in the folder where you run the tests!

### CMake
- CMake build are usually run in a separate directory the location of which is chosen by the user. Therefore, in the repository's main directory, type `mkdir build` and `cd build`.
- Next, configure your CMake build using `cmake .. <options...>`. The most relevant options are:
  - `-DCMAKE_BUILD_TYPE=<type>` where `<type>` is one of `Debug`, `Release`, `MinSizeRel` and `RelWithDebInfo`. Rather self-explanatory. Controls compiler optimization and debug symbol generation.
  - `-DCMAKE_CXX_COMPILER=<compiler>` The C++ compiler to use. Defaults to `c++` which is an alias for g++.
  - `-DCAST_USE_ARMADILLO=<On|Off>` Whether to use Armadillo as mathmatrix backend. Defaults to off.
  - `-DCAST_USE_OPTPP=<On|Off>` Whether to enable the [OPT++ library](https://software.sandia.gov/opt++/) features. Requires that `-DCMAKE_SYSTEM_LIBRARY_PATH=<path>` is set to the OPT++ installation directory. Defaults to off.
  - `-DCAST_USE_PYTHON=<On|Off>` Whether to enable the Python integration. As with the Premake build system, this requires that Python 2.7 is installed. Defaults to off.
- Next, build CAST with `make`. To skip building unit tests, use `make CAST`.
- The CAST exetutable is called `CAST`. The unit tests are in the executable `CAST_test`.
- If you need multiple configurations (e. g. Debug/Release, Eigen/Armadillo...) you can build them in separate directories.