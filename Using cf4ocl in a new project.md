This guide presumes you have _cf4ocl_ installed in your system.

### Include header

Source files should first include the _cf4ocl_ header:

```c
#include <cf4ocl2.h>
```

### Compiling and linking

#### CMake

If client code uses CMake as its build system, then it is very simple
to integrate _cf4ocl_. Copy the [Findcf4ocl2.cmake](https://github.com/FakenMC/cf4ocl/blob/master/cmake/Modules/Findcf4ocl2.cmake)
file to your CMake modules folder, then add the following lines to your
`CMakeLists.txt` file:

```
# Find required libraries
find_package(PkgConfig REQUIRED)
find_package(cf4ocl2 REQUIRED)
pkg_check_modules(GLIB REQUIRED glib-2.0>=2.32.1)

# Library include directories
include_directories(${GLIB_INCLUDE_DIRS} ${CF4OCL2_INCLUDE_DIRS})
```

CMake can then create the project or build files for several targets
such as Unix Makefiles, Visual Studio, Xcode, Eclipse, etc.

The [cf4ocl-examples](https://github.com/FakenMC/cf4ocl-examples)
project follows this approach.

#### Manually

If you prefer to manually set build options, directly in the
compiler/linker options, in a makefile or in your IDE, follow these
guidelines.

##### Compiling

Depending on how _cf4ocl_ was installed, it may be necessary to specify
the location of the _cf4ocl_ header with the `-I` flag. The same is true
for the GLib and OpenCL headers, which are included by the _cf4ocl_
header. For GLib, instead of directly specifying the header location,
it is also possible to use `pkgconfig` instead:

    `pkg-config --cflags glib-2.0`

##### Linking

It is necessary to specify the use of _cf4ocl_ and OpenCL with the `-l`
flag, e.g.:

    -lcf4ocl2 -lOpenCL

Again, depending on how _cf4ocl_ and OpenCL are installed, it may be
necessary to specify the location of respective shared libraries with
the `-L` flag. For GLib, `pkgconfig` is again the preferred approach:

    `pkg-config --libs glib-2.0`

##### Example with gcc or Clang

For example, to compile a simple program which uses _cf4ocl_ with gcc,
one could do:

    $ gcc `pkg-config --cflags glib-2.0` myprog.c -o myprog -lcf4ocl2 `pkg-config --libs glib-2.0` -lOpenCL

This command will build (compile and link) the program, assuming both
OpenCL and _cf4ocl_ shared libraries are in gcc's search path. With
Clang the command is the same, just replace `gcc` with `clang`. OSX
users should replace `-lOpenCL` with `-framework OpenCL`.
