## Requirements

### Software dependencies

* [GLib](https://developer.gnome.org/glib/), v2.32 or higher
* [An OpenCL implementation](OpenCL implementations)

### Build tools

* C compiler ([GCC](https://gcc.gnu.org/) is _cf4ocl_ reference compiler)
* [CMake](http://www.cmake.org/)
* [Git](http://git-scm.com/) (optional, for cloning and version checking)
* [Doxygen](http://www.doxygen.nl/) (optional, for building documentation)

## Linux

To do.

## Windows 

### Using MingGW

* Download and install [CMake](http://www.cmake.org/)
* Download and install [MinGW](http://www.mingw.org/)
* Download and install [Git](http://git-scm.com/download/win)
* Download [OpenCL headers](http://www.khronos.org/registry/cl/) into C:\MinGW\include\CL (assuming MinGW was installed in the C:\MinGW folder)
* Download [GLib all-in-one bundle](http://www.gtk.org/download/win32.php), and install using this [tutorial](http://www.gtk.org/download/win32_tutorial.php)
* Clone _cf4ocl_ into your work folder, go to _cf4ocl_ folder
* Run the CMake GUI, then:
    * Choose the _cf4ocl_ folder as the source directory
    * Chose a new empty folder (e.g. `build`) as the binary  directory
    * Specify the location of GLib and OpenCL libraries and headers
    * Click "Configure", then "Generate"
* To build _cf4ocl_: using the MinGW command prompt, go to the `build` directory and run `mingw32-make.exe`
* To build and install _cf4ocl_ system wide: using an elevated priviledges command prompt, go to the `build` directory and run `c:\MinGW\bin\mingw32-make.exe install`

### Using Visual Studio

To do

## MacOSX

To do