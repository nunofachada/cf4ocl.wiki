This is an alternative guide building your project with cf4ocl without
`pkg-config`. Click [here](Using-cf4ocl-in-a-new-project) for the main
(and preferred) approach using `pkg-config`.

This guide assumes you have [cf4ocl installed in your system](Build-and-install-from-source).

### Include header

Source files should first include the _cf4ocl_ header:

```c
#include <cf4ocl2.h>
```

### Compiling and linking

There are two ways of using _cf4ocl_ in your project:

* Using the [CMake](http://www.cmake.org/) build framework.
* Manually specifying compiler options in the command line.

The latter option gives a good idea of how to specify these dependencies
with other build systems.

#### CMake

If the project uses CMake as its build system, there are two ways to
specify _cf4ocl_ and its dependencies:

1. Using finder modules
2. Specify dependencies directly

##### Using finder modules

Download the following CMake library finder modules and place them in
your local CMake modules folder (usually ${PROJECT_DIR}/cmake/Modules).

* [LibFindMacros.cmake](https://github.com/Tronic/cmake-modules/blob/master/LibFindMacros.cmake)
* [Findcf4ocl2.cmake](https://github.com/fakenmc/cf4ocl/blob/master/cmake/Modules/Findcf4ocl2.cmake)
* [FindGLIB.cmake](https://github.com/WebKit/webkit/blob/master/Source/cmake/FindGLIB.cmake),
or any other GLib finder module from the web.
* [FindOpenCL.cmake](https://raw.githubusercontent.com/Kitware/CMake/master/Modules/FindOpenCL.cmake):
this might not be required if the OpenCL headers are available system-wide.

Then add the following lines to your `CMakeLists.txt` file:

```cmake
# Find required libraries
find_package(GLIB REQUIRED)
find_package(OpenCL REQUIRED) # Might not be required if the OpenCL headers are available system-wide
find_package(cf4ocl2 REQUIRED)

# Library include directories
include_directories(${CF4OCL2_INCLUDE_DIRS} ${GLIB_INCLUDE_DIRS} ${OPENCL_INCLUDE_DIRS})
```

Then, for each target, specify _cf4ocl_ as a link library:

```cmake
add_executable(myprog myprog.c)
target_link_libraries(myprog ${CF4OCL2_LIBRARIES})
```

If you use functions from GLib or OpenCL in your code, you'll also need
to specify them as link libraries.

#####  Specify dependencies directly

In this case you specify the dependencies, but most likely their
locations will have to be set manually. This method is not recommended
and may not work properly on some systems. Add the following lines to
your `CMakeLists.txt` file:

```cmake
# GLib
find_library(GLIB_LIBRARIES glib-2.0) # Not required if you don't use GLib functions directly
find_path(GLIB_INCLUDE_DIR glib.h)
find_path(GLIB_CONFIG_INCLUDE_DIR glibconfig.h)
set(GLIB_INCLUDE_DIRS "${GLIB_INCLUDE_DIR}" "${GLIB_CONFIG_INCLUDE_DIR}")

# OpenCL
find_library(OPENCL_LIBRARIES OpenCL) # Not required if you don't use OpenCL functions directly
find_path(OPENCL_INCLUDE_DIRS CL/cl.h) # Might not be required if the OpenCL headers are available system-wide
# For OSX replace CL/cl.h with OpenCL/cl.h in the above command

# cf4ocl2
find_library(CF4OCL2_LIBRARIES cf4ocl2)
find_path(CF4OCL2_INCLUDE_DIRS cf4ocl2.h)

# Library include directories
include_directories(${CF4OCL2_INCLUDE_DIRS} ${GLIB_INCLUDE_DIRS} ${OPENCL_INCLUDE_DIRS})
```

Then, for each target, specify _cf4ocl_ as a link library:

```cmake
add_executable(myprog myprog.c)
target_link_libraries(myprog ${CF4OCL2_LIBRARIES})
```

If you use functions from GLib or OpenCL in your code, you'll also need
to specify them as link libraries.

#### Manually

##### Compiling

Depending on how _cf4ocl_ was installed, it may be necessary to specify
the location of the _cf4ocl_ header with the `-I` flag. The same is true
for the GLib and OpenCL headers, which are included by the _cf4ocl_
header. For example, on Ubuntu with _cf4ocl_ installed in `/usr/local`,
using the OpenCL headers provided by the [AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/),
and the GLib version installed from the official Ubuntu repositories:

    -I/usr/local/include -I/opt/AMDAPP/include/ -I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include

You may have to change this depending on your OS and its configuration.

##### Linking

It is necessary to specify the use of _cf4ocl_ with the `-l` flag, e.g.:

    -lcf4ocl2

Again, depending on how _cf4ocl_ is installed, it may be necessary to
specify its location with the `-L` flag, e.g.:

    -L/usr/local/lib

If you use functions from GLib or OpenCL in your code, you'll also need
to specify them with `-l`, and possibly `-L`.

##### Example with gcc or Clang

For example, to compile a simple program which uses _cf4ocl_ with gcc,
one could do:

    $ gcc -I/usr/local/include -I/opt/AMDAPP/include/ -I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include myprog.c -o myprog -lcf4ocl2 -L/usr/local/lib

This command will build (compile and link) the program. With Clang the
command is the same, just replace `gcc` with `clang`. Try it with the
[tutorial](http://www.fakenmc.com/cf4ocl/docs/latest/tut.html) program.
