The C/C++ build process consists of 3 main steps in order to generate a working 
executable:

  1. [Pre-Processing](Pre‐Processing)
  2. [Compiling](Compiling)
  3. [Linking](Linking)

This information might seem lower level than you want to understand at first, 
but I find that understanding the stages of the build process can help you 
debug build errors. Your compilor will likely tell if your build error was with 
the compilor or the linker, and knowing a little bit about what those processes 
do can help you know where to look for your bug. Also, learning obout the 
pre-processor can help you understand how the pre-processor directives, work, 
such as `#include <some_library>`, `#ifndef`, `#ifdef`, and `#define`.
