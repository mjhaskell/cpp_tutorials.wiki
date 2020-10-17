CMake is a build system tool used to organize your C/C++ project and link
external libraries, and CMake is one of the (if not the) most commonly used
build systems. Your project could be built from the command line using gcc with
specified options; however, this can be complicated if there are more than a few
files involved in the build. The gcc commands can be orgainzed into a Makefile,
but only on unix machines. CMake is supported on more operating systems and has
the big added bonus of having built-in support with many IDEs. With CMake, you
write CMakeLists.txt files that are more readable than the other options. CMake
has a lot of functionality and documentation can easily be found with a quick
Google search. When starting out, it is most likely suffiecient to be familiar
with just a couple of the main CMake features.

Here are the topics covered in this wiki:
1. [Using CMake](Using-CMake)
1. [Minimal CMakeLists.txt](Minimal-CMakeLists)
1. [Including Dependencies](Including-Dependencies)
1. [Making Libraries](Making-Libraries)
1. [Variables](CMake-Variables)
1. [Functions](CMake-Functions)
1. [Debugging](Debugging-CMake)
1. [Logic](CMake-Logic)
1. [Tests](CMake-Tests)
