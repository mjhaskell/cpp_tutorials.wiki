A library is a type of target that can be created with CMake; it is a collection
of compiled code (functions, classes, etc.) that does not have `int main()`
defined, meaning that it cannot be executed. If you have code that you would
like to use in multiple executables, then you should create a library for that
code and link the library to all applicable executables.

You can list all source files when using `add_executable()`; however, there is a
line of thinking that `add_executable()` should only list the single file that
contains `int main()` and all other source files should be separated out into
libraries. You can decide for yourself, but I personally feel that using
libraries is cleaner and more portable.

## Basic CMakeLists with Library
This [repo][libraries] contains a modified version of the minimal
`CMakeLists.txt` that separates the function that prints "Hello, world!" into a
library that is then linked to the main executable. Let's walk through the file
to understand what is different:

```cmake
cmake_minimum_required(VERSION 3.0.2)
project(libraries)

add_library(hello STATIC src/hello.cpp)
target_include_directories(hello PUBLIC include)

add_executable(${PROJECT_NAME} src/main.cpp)
target_link_libraries(${PROJECT_NAME} hello)
```

First, there is the same 2 project configuration lines at the top. Then the
hello library is created as a target. Finally, the main executable target is
created with the same name as the project and the hello library is linked to it.

## Creating a Library
The steps for creating a library hopefully look very familiar to those for
creating an executable, because the process is the same! Both libraries and
executables are targets within CMake and have nearly identical setup processes.

### Declare the Library
```cmake
add_library(hello STATIC src/hello.cpp)
```

#### Library Name
A library target is declared with the `add_library()` function. The first
argument to this function is the name you want to give to the library target; it
is technically the only required argument, but you most likely want to specify
the other arguments explicitly.

#### Library Type
The second argument is the type of library you are creating (`STATIC` | `SHARED`
| `INTERFACE` | etc.). `STATIC` creates a static library while `SHARED` creates
a dynamic library. There are pros and cons to both. Static libraries (.lib or .a
files) are actually compiled into the binary executables that use it and are not
executable on their own. Every executable that links a static library receives
its own copy of the library (well only functions and variables used by the
executable will be linked to avoid extra bloat). This means that whatever
version of the library that was used when the executable was compiled will be
permanent. On the other hand, dynamic libraries (.dll or .so files) are
executable on their own and are loaded at run-time.  This means that newer
versions of the library can be compiled and linked to the executable as long as
the interface remained the same; it also means that every executable that links
a dynamic library re-uses the same code and separate threads can even use the
library at the same time. A header-only library is an interface library that
doesn't actually have compiled code; instead, you basically set properties for
the target that make it easier for the end user.  For other types of libraries,
check out CMake's documentation. You might also consider searching for more
information on static vs dynamic libraries.

#### Library Souce Code
The final argument(s) is a list of source files for the library. In this case,
the `hello` library only has 1 source file that contains a single function to
write "Hello, world!" to the console. The path to the source files should be
relative to the location of the `CMakeLists.txt` file.

### Add Dependencies
```cmake
target_include_directories(hello PUBLIC include)
```

In this simple
example, only the include path needed to be specified so that the compiler knows
where to look for the header files associated with the library's source files.
This project placed header files in the `include` directory.

By making the included directories `PUBLIC`, the main executable that links the
`hello` library did not need to call `target_include_directories()` for the
header files used in the library. If the library had used `PRIVATE` then the
main executable would have to manually add the include path for library header
files. This is why I would recommend using `PUBLIC` when creating a library.

Just like executable targets, library targets need to link other libraries if
they use code from other libraries. See [Including Dependencies][deps] for more
information on this.



<!-- links -->
[libraries]: https://github.com/mjhaskell/cpp_tutorials/tree/master/cmake/libraries
[deps]: Including-Dependencies
