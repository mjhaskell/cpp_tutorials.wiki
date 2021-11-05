This page will show you how to write your own minimal `CMakeLists.txt` that can
be used to build your project. My first exposure to a `CMakeLists.txt` was a
file automatically generated with a ROS package, and that file was really long
and mostly full of unnecessary comments. If you are like me, that file was
intimidating to try to read and confusing to understand. Complexity can be
added, but a basic `CMakeLists.txt` file will work for many cases and is
actually rather simple to understand.

## Minimal CMakeLists.txt Breakdown
This [repo][min_cmake] contains an example `CMakeLists.txt` that can be used as
a starting place for many projects. Let's walk through the file to understand
what is happening:

```cmake
cmake_minimum_required(VERSION 3.0.2)
project(minimal_cmake)

add_executable(${PROJECT_NAME} src/main.cpp)
target_include_directories(${PROJECT_NAME} PRIVATE include)
```

### Configure Project
```cmake
cmake_minimum_required(VERSION 3.0.2)
project(my_project)
```

These 2 lines are generally included at the top of a top-level `CMakeLists.txt`
in a project. The first line specifies the minimum required version of CMake.
CMake is an actively maintained project where updated versions come out from
time to time that often have new functions. You should set the minimum version
so that any functions you use are available in that version, meaning that anyone
who has that version of CMake or newer can build your code. It can be difficult
to support backwards compatibility, so the simplest method for choosing the
minimum version to list on your project is to use the version you have
installed. You can check which version of CMake you have installed by running
`cmake --version` in a terminal.

If you want to be thorough and support some backwards compatibility, you can try
to look at this [CMake history] to get an idea for what version to use.  I often
try use the current version of CMake that ROS uses (which is 3.0.2 at the time I
am writing this) because official ROS packages must support that version. Most
likely your computer has a much newer version of CMake installed, so don't just
list this version if you aren't sure. In a research setting at a university,
most people will have modern CMake versions since they will most likely use the
most recent version of Ubuntu. If you are required to use older versions of
Ubuntu and CMake, then you'll want to make sure you only use functions supported
in the minimum version for your project.

The second line above specifies the name of your project. You can call it
whatever you want. I believe uppercase, lowercase, and underscores are
available. If you ever receive a warning message saying you didn't follow naming
conventions, then just modify the name how it wanted. A project name should be
given to top-level `CMakeLists.txt` files. The `project()` function can also
specify things like version and language like this:

```cmake
project(my_project
    VERSION 0.1.0
    LANGUAGES CXX
    DESCRIPTION "Short discription of project"
    )
```

Production code will likely need to have a version, but research code probably
doesn't. Also, the language can be inferred from the file extensions in your
target, making it unnecessary, but sometimes you might want/need to specify the
language in the `project()` function.

<!-- ### Add Desired Libraries
```cmake
find_package(Eigen3 REQUIRED)
#add_subdirectory(lib/<lib_dir_name>)
```

The `find_package()` function looks for libraries installed to your system that
have their own CMake configuration. These are things that need to be installed
manually by the user, such as Eigen. If the package is not optional then you
should include the keyword `REQUIRED` after specifying the package name. Also,
if you only need some pieces of the library you can use the keyword
`COMPONENTS`. For example, you can do this with a ROS package:

```cmake
find_package(catkin REQUIRED COMPONENTS roscpp std_msgs)
```

The `add_subdirectory()` function looks for local libraries inside of your
project. It is common to create a `lib` folder in the project and clone/create
any libraries they want to use locally into that folder. Our example doesn't use
any local libraries, so this line is commented out. If you're interested, this
command looks for a `CMakeLists.txt` inside the location you specify and runs
that CMake configuration, adding it to your project. -->

### Declare Executable
```cmake
add_executable(${PROJECT_NAME} src/main.cpp)
```
<!-- #target_link_libraries(${PROJECT_NAME} ${EIGEN3_LIBRARIES}) -->

The `add_executable()` function will create an executable file with the name of
the first argument passed into the function. In this case, the `PROJECT_NAME`
CMake variable was used; therefore, the executable will be called
`minimal_cmake`. All of the source code files included in the project should be
listed in this function. Each filename needs to be separated with whitespace and
using a new line for each file helps keep things more readable. I have seen
header files listed in here before, but they are technically not needed
(remember that `#include` copies header files into source files, so by listing
the source files here you basically are listing the header files). Maybe some
IDEs require it though. If you ever find the need, you can list header files
here without causing any harm.

Something to be aware of is that executables, as well as libraries, are called
targets. So our call above will create a target called `minimal_cmake` (because
that is what `${PROJECT_NAME}` evaluates to). CMake is built around the idea of
targets (the main purpose of a build system is to create targets) so there
are many functions that allow you to set or change properties of a target.

### Add to Include Path
What I mean by include path is where your computer will look for files when you
use a `#include` statement in the code. Many header files are shipped with your
C++ compiler where you can use them without having to do anything, such as
`<iostream>` and `<vector>`, but the computer needs to be told where to look for
all other header files and this is done with CMake. In this simple project,
there is a header file located in the `include` directory, so we need to tell
CMake about it so that we can use `#include "hello.hpp"` in `src/main.cpp`. I am
going to show you the method I was originally taught, but I don't think it is
the "best practice" way to do it. You would use this function *before* adding
the executable:

<!-- ```cmake
include_directories(include ${EIGEN_INCLUDE_DIRS})
``` -->
```cmake
include_directories(include)
```

It is common to create an `include` directory in a project where header files
are stored. It is also common to have another directory layer, such as
`include/<project_name>`. In this case, the `include_directories(include)`
function we used only looks inside of `include`, so if our file was located in
`include/minimal_cmake/hello.hpp` then the code would have to use

```cpp
#include "minimal_cmake/hello.hpp"
```

rather than just using `#include "hello.hpp"`.

You can include multiple directories with the `include_directories()` function
by just listing out each directory you want on the include path separated with
whitespace (either a space or a new line). The main reason you would need to add
more than just `include` to the include path is if your target uses a library,
but we will cover inluding dependencies in a later presentation. For now, we
will just stick with the `include` directory since it is all we need.

Now let's look at the function in our example `CMakeLists.txt` file:

```cmake
target_include_directories(${PROJECT_NAME} PRIVATE include)
```

<!-- If you are using an external library (or even a library built in your
project) you will need to add their included directories to the path of your
target as well. When you call `find_package()`, that defines a few variables for
the package you are including. One of these variables is
`<package_name>_INCLUDE_DIRS` and to access the value of a variable in CMake you
need to use `${<variable>}`. You might be able to see how you could modify the
`include_directories()` function to fit the needs of your own project, but
including dependencies will be covered in a later presentation. -->


<!-- - `add_dependencies()` - specify other targets as dependencies so CMake knows to
  compile them first
- `target_link_libraries()` - tells linker where to find function declarations -->

The target must already exist for this command, so it must go *after* creating
the executable target. The function is basically the same as
`include_directories()` except it limits the scope to a single target, making it
safer (just like how you should avoid global variables in code). Also, you must
specify PUBLIC, PRIVATE, or INTERFACE with this function. You can check the
CMake documentation for more information on this, but for now I will generally
recommend using PRIVATE for executables and PUBLIC for libraries. This is
because libraries are intended to be used by other targets but executables are
kind of their own thing.

**NOTE: If your build fails because it cannot find an existing header
file, the first place you want to look is your include path in CMake.**

## Wrap it up
Now that we understand the basic `CMakeLists.txt` in this
[directory][min_cmake], we can follow the instructions on
[using CMake](Using-CMake) to build our executable. After running `make`, you
should see a new executable in the `build` directory called `minimal_cmake`. If
you run it then you will see "Hello, world!" printed out to the console.

<!-- If your project is using a library with compiled code, then you will have to
link those libraries to executable you are creating (also called a `TARGET`).
That is what `target_link_libraries()` does. In our case, Eigen is a header only
library and doen't contain any compiled code, so we did not need to link
anything. If Eigen did have compiled code already, the `find_package()` function
creates another variable of the form `<package_name>_LIBRARIES>` which we would
have to include. The example above used `${EIGEN3_LIBRARIES}`, but the line is
commented out because it isn't needed. If you uncommented the line, everything
would still work, but nothing would change. This is because the variable
`EIGEN3_LIBRARIES` is just empty, so nothing actually is linked. -->

<!-- **NOTE: if you run into build errors that mention linking errors,
you might want to check your `target_link_libraries()` function.** -->

<!-- Links -->
[min_cmake]: https://github.com/mjhaskell/cpp_tutorials/tree/master/cmake/minimal_cmake
[CMake history]: https://cliutils.gitlab.io/modern-cmake/chapters/intro/newcmake.html
