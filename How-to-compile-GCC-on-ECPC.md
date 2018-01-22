- Download Source tarball via https://gcc.gnu.org/releases.html
- Unpack with $ tar xf path/to/gcc/source.tar.something
- cd to main folder of gcc source tarball
- There, run $ ./contrib/download_prerequisits to acquire the GMP, MPFR and MPC libraries 
- Mkdir a new directory for building somewhere, it may NOT be a subdir of GCC-Source-Folder, then cd to the new folder
- run $ path/to/gcc/root/folder/./configure --disable-multilib --prefix=path/to/where/the/new/gcc/should/be/installed/./
(we don't have x86 libs on ECPC so multilib support is off, we may only build x64 with our new compiler then, as it is the case with the already present GCC versions)
- run $ make -j 2 (this requires some 5Gb (~) free space, -j 2 enables parallelized building -> faster, takes about 2h)
- run $ sudo make install (needs root priv)
- done


______
via https://gcc.gnu.org/install/