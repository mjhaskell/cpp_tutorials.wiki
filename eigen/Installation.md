## Easy Way
If you don't really care too much about which version you install, then the 
easiest way to install Eigen is with apt:
```shell
sudo apt install libeigen3-dev
```

## Build from Source
At the time this document was created, this installed version 3.3.4 while the 
newest version is 3.3.7. So here is how you can install from source (you can 
choose a different location, but I use `~/software`):
```shell
cd ~/software
git clone https://gitlab.com/libeigen/eigen.git
git checkout tags/3.3.7
mkdir build && cd build
cmake ..
sudo make install
```

Hopefully those steps are pretty straight forward, especially if you already 
went through the [CMake tutorial](CMake). Note that these instructions are 
specifically installing version 3.3.7, so as new releases come out you can 
always `git pull`, `checkout` the desired tag, and then install the desired 
release.

## Include in Your Project
After you either installed with apt or built Eigen from source, the header files
should be available on your system path. To include them in your project, add 
theses lines to your `CMakeLists.txt`:
```cmake
cmake_minimum_required(VERSION 2.8.3)
project(my_project)

find_package(Eigen3 REQUIRED) # ADD THIS LINE

include_directories(
    include
    ${EIGEN3_INCLUDE_DIRS} # ADD THIS LINE
    )

add_executable(${PROJECT_NAME}
    main.cpp
    )
```

