The second stage of the build process involves the compilor. The compilor can 
take steps to optimize your code, which some people add as it's own step in the 
build process. For our purposes here, we will include optimization as a part of 
the compiling stage. 

The basic idea is that the compiler will go through each `.cpp` (or `.c`) file 
specified in your project to compile the code (remember that header files are 
not really a thing at this point because they were copied into the source files 
during the pre-processing stage). The compilor will check the syntax of your 
code and will throw errors if there are any issues (e.g. you were missing a 
semi-colon or something like that).

**Remember that the compilor will mostly throw syntax errors. This can be 
useful when trying to debug.**

Really, the compilor converts your C++ code into Assembly code that the 
computer can actually understand. The new code files are "object" files that 
have a `.o` extension, but which won't be understandable if you try to read 
them. At the end of this stage, there still is not an executable file you can 
run. The object files contain instructions for the functions you defined, but 
your machine still does not fully know how to use those functions.

A quick note on optiization: your compilor can change the way you expect your 
code to run. For example, if you declare and initialize a variable without using
it later, the optimizer might remove this variable completely from your 
executable. This can be annoying if you created a temporary variable to look at 
for debugging purposes, but the optimization will generally help your code run 
faster and more efficiently when your project is done. Also, building in Debug, 
Standard, or Release mode will play a role in how much optimization happens to 
your code. 

