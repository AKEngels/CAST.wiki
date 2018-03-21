- clone dftbplus github repository: https://github.com/dftbplus/dftbplus
- clone necessary submodules: https://github.com/dftbplus/mpifx and https://github.com/dftbplus/scalapackfx
- copy those submodules into the folders where they should be (see in .gitmodules)
- in dftbplus folder: $ cp sys/make.x86_64-linux-gnu make.arch
- in make.arch: FXX = gfortran-5, CC = gcc-5
- in make.config: WITH_SOCKETS := 0 and WITH_ARPACK := 0 and INSTALLDIR := /apps/dftbplus
- $ make -j4
- $ sudo make install

[- in .cshrc: alias dftb+ /apps/dftbplus/bin/dftb+]

see also: https://github.com/dftbplus/dftbplus/blob/master/INSTALL.rst