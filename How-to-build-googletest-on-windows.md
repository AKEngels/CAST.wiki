CAST includes a prebuild gmock library in the "optional_files" folder.
If you use premake5 to get a makefile or VS Solution, everything should be fine.
In case not everything is fine follow this instruction:


1. Clone googletest from https://github.com/google/googletest
2. Download cmake from https://cmake.org and install
3. Open a cmd and navigate to your target build directory (empty folder, such as C:\dev\gtest\ )
4. Run `"C:\Program Files\CMake\bin\cmake.exe" "C:\Insert\the\path\to\the\googletest\GitHub\main\folder"`
5. Cmake created a Visual Studio Solution to build googletest in the target build folder.
6. Open the .sln file
7. Change Configuration from "Debug x86" to "Release x86"
8. To be safe, on the right in the Visual Studio window, in the project-folder-explorer, right-click the proejct "gmock". Open options. Navigate to C/C++ -> all options. Find option runtime library. It should be set to "Multithreaded-DLL \MD". If not, select "Multithreaded-DLL \MD".
9. Build project gmock, this will yield a file named gmock.lib
10. Copy gmock.lib to cast/optional_files/windows_precompiled_libs/

Note that gtest can only be run in x86 mode. I have yet to figure out a way to compile gtest in x64. However, this is of lesser priority anyway.