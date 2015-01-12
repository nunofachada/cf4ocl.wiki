## Alternative for building your project with cf4ocl without pkg-config

#### CMake

Copy the [Findcf4ocl2.cmake](https://github.com/FakenMC/cf4ocl/blob/master/cmake/Modules/Findcf4ocl2.cmake)
file to your CMake modules folder. Then get a GLib finder CMake module from the web (for example [this one](https://github.com/WebKit/webkit/blob/master/Source/cmake/FindGLIB.cmake) - not tested), and put it along side the _cf4ocl_ module. Then add the following lines to your `CMakeLists.txt` file:

```
# Find required libraries
find_package(GLIB REQUIRED)
find_package(cf4ocl2 REQUIRED)

# Library include directories
include_directories(${CF4OCL2_INCLUDE_DIRS} ${GLIB_INCLUDE_DIRS})
```

Then, for each target, specify _cf4ocl_ as a link library:

```
add_executable(myprog myprog.c)
target_link_libraries(myprog ${CF4OCL2_LIBRARIES})
```

#### Manually

##### Compiling

Depending on how _cf4ocl_ was installed, it may be necessary to specify
the location of the _cf4ocl_ header with the `-I` flag. The same is true
for the GLib and OpenCL headers, which are included by the _cf4ocl_
header. For example:

    -I/usr/local/include -I/opt/AMDAPP/include/ -I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include

##### Linking

It is necessary to specify the use of _cf4ocl_ with the `-l` flag, e.g.:

    -lcf4ocl2

Again, depending on how _cf4ocl_ is installed, it may be necessary to 
specify its location with the `-L` flag, e.g.:

    -L/usr/local/lib

##### Example with gcc or Clang

For example, to compile a simple program which uses _cf4ocl_ with gcc,
one could do:

    $ gcc -I/usr/local/include -I/opt/AMDAPP/include/ -I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include myprog.c -o myprog -lcf4ocl2 -L/usr/local/lib

This command will build (compile and link) the program. With
Clang the command is the same, just replace `gcc` with `clang`.