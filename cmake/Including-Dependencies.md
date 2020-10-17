There are several ways to include dependencies into a project, so we will
discuss a few of them here with their pros and cons:

  1. [Include System Installed Packages](#Include-System-Installed-Packages)
  1. [Include Projects from Subdirectory](#Include-Projects-from-Subdirectory)
  1. [Include Online Git Projects](#Include-Online-Git-Projects)

In general, there are more steps than just including the dependency. There are 3
common commands you might need to use, depending on the situation, where the
first argument is the target you are configuring:

  1. `add_dependencies()`: specifies build order - list all targets that your
     target depends on so they are built first
  1. `target_include_directories()`: adds to target's include path - list all
     directories from which you will need to include header files
  1. `target_link_libraries()`: adds to target's linker path - list all library
     targets your target uses so the linker knows how to find function
     definitions

`add_dependencies()` probably only needs to be used if the dependencies are
being built at the same time as your target. Often times if you didn't include
this line when you should have then your build will break the first time you try
it...but that first attempt likely built the dependency, so a 2nd built attempt
can be successful. It is annoying to have to build twice, so if you find this
error, make sure to use `add_dependencies()` to fix the issue.

`target_include_directories()` (or the global equivalent
`include_directories()`) will most likely be required. If you try to `#include`
header files from your dependency (e.g. `#include <Eigen/Core>`) then the
directory containing the header files will need to be added to your target's
include path.

`target_link_libraries()` will need to be used if you are going to use a library
from the dependency that is already compiled. This means that header only
libraries, like Eigen, do not need to use this function.

The dependency might have instructions online or in a README that explain how
you can properly include it in your project. If not, you might need to dig
through their `CMakeLists.txt` to find the variable names of the targets and
directories you need to include.

## Include System Installed Packages
Packages that have been installed system-wide with a package manager like `apt`
or that were cloned, built, and installed manually can be included with the
CMake function `find_package()`, that is if the package was configured for
CMake. Some example packages include Eigen, OpenCV, GTest, and catkin. Here is a
simple use case:

```cmake
find_package(Eigen3)
```

This function looks on the system path for CMake config files to set up the
dependency correctly. A package can be declared as `REQUIRED` or `OPTIONAL`. An
example of an optional package is GTest, which is only needed if the user wants
to build and run the tests. Specific components can be included as well as such:

```cmake
find_package(catkin REQUIRED COMPONENTS
    roscpp
    stdmsg
    )
```

There are other things you can do with `find_package()`, but I won't be able to
list them all here. I will at least mention that you can specify a specific
version and you can check if the dependency was found using the
`<package>_FOUND` variable. This is useful to set up optional packages, like
building tests if `GTest_FOUND`, and you could potentially write a script to
acquire the missing dependency if it isn't on the system. Check CMake's
documentation for more details. There are so many versions of the documentation
that I am not including a link here, but a quick Google search of "cmake
find_package" will bring it up.

Once the package is found, you will need to link the targets and include the
directories you want to use from the dependency. Generally, `find_package()`
will define the variables `${<package>_INCLUDE_DIRS}` and
`${<package>_LIBRARIES}>`, so after declaring an executable you would do:

```cmake
add_executable(my_exe ...)
target_include_directories(my_exe PRIVATE ${EIGEN3_INCLUDE_DIRS})
#target_link_libraries(my_exe ${EIGEN3_LIBRARIES})
```

I commented out the last line because Eigen is header only and doesn't have a
compiled library I need to link to; you could uncomment the last line and
everything would work fine because ${EIGEN3_LIBRARIES} is an empty variable.
Other libraries will require the last line though, so I just wanted to show an
example.

Pros:
  - Very easy to use (if the package is installed system-wide)
  - System packages are already built so your project doesn't have to spend time
  compiling the dependency

Cons:
  - Causes build errors if REQUIRED packages are not found
  - CMake will not do anything to install missing packages
  - User doesn't have instructions to aquire missing dependencies
  - User may have a different version of the package installed to the system
  causing incompatibilities

#### Understanding when to use
Probably only common, highly used, and stable packages should be installed to
the system. The package also needs to be set up with the CMake build system so
that `find_package()` can actually find the package. Some people argue that a
build should be fully "Hermetic" (meaning that all dependencies are built with
the project) so that anyone using the project is garaunteed to have all of the
dependencies. I think this makes sense for a company selling a product because
I'm sure customers would be upset if they found out they were missing a
dependency somewhere. For a research lab at a university, I don't know if it is
as big of a deal as long as a majority of the lab use the package in question
regularly. These could be things like Eigen, GTest, and OpenCV, but it might
prove difficult to ensure that everyone always has the same version of a package
(only a problem if the package doesn't maintain backwards compatibility or if
newer features are used). In summary, there may be a few packages a research lab
decides to use with `find_package()` (always including instructions to aquire
the dependency in the project's README), but it probably should not just be the
"go to" option. Also, it likely isn't the best option for research code to be
installed to the system.

Side Note: If you are interested in creating an installable CMake package, you
have to set up install instructions in the CMakeLists.txt file and create a file
in CMake's path so it can be found. I haven't done it myself and won't go into
full detail here, but you can look in places like `/usr/lib/cmake` and
`/usr/share/cmake` to find examples.

## Include Projects from Subdirectory
It is common to have subdirectories in a project with their own CMakeLists.txt.
In fact, some people say that every directory with source code should have its
own CMakeLists.txt. I don't always see a CMakeLists in `src`, but I have often
seen it inside of `test` and in `lib/<package>`. In a top-level (or just higher
level) CMakeLists.txt, you can add subdirectories with their own CMakeLists.txt
file using the `add_subdirectory()` command. This function simply sources the
CMakeLists.txt inside of the subdirectory and adds the configuration to the
parent project, meaning that targets (libraries and executables) in the
subdirectory are available for use. The usage is fairly straight-forward:

```cmake
add_subdirectory(test)
add_subdirectory(lib/<package>)
```

It is quite common for this method to be used in conjunction with Git, such as
submodules. Often, libraries are built to be used in several different projects
where the library is its own Git repo. The library repo can be cloned into a
project's `lib` directory as a Git submodule (or other similar methods). As long
as the library has its own CMakeLists.txt, then the `add_subdirectory()` command
above will include it into the parent project.

It is possible that the subdirectory defined the `${<package>_INCLUDE_DIRS}` and
`${<package>_LIBRARIES}` variables to make it easy for you to use, but you might
need to dig through its `CMakeLists.txt` to find the information for the 3
common function mentioned at the top of this file.

Pros:
  - Very easy to use
  - CMake manages the build process of the subdirectory
  - Dependency is contained entirely in the project at a specific version so
  everyone using the project is working with the same code
  - Each project can include the subdirectory at a specific version

Cons:
  - The subdirectory must explicitly be a part of the project's file system even
  if the user will never have need to edit files in the subdirectory
  - Each project can include the subdirectory at a specific version, so it is
  possible for a copy of the same code to exist in several locations within a
  single project (especially when using ROS)

#### Understanding when to use
Use `add_subdirectory()` whenever it makes sense for the subdirectory to exist
in the file system of the project. For libraries in `lib`, this would be
something that might be developed in conjuction with the project. In my opinion,
Git submodules seem to hint that development is occuring within the submodule
that the project wants to track and that might need to be updated. Things that
probably will not need to update or be developed by the user don't need to be
included in a project's file system. Therefore, in my opinion again,
`add_subdirectory()` is not really the best option in that case. Examples
include Eigen, GTest, OpenCV, and any other external library that you aren't
developing yourself.

## Include Online Git Projects
CMake can clone a repo directly into the build directory where it is available
and out of sight. There are multiple ways to go about this and the process is
somewhat unique to each online dependency, making this method a bit more
complicated. This is probably the "best practice" method for dependencies that
are not being developed along with the project even though it can be a little
more complicated.
