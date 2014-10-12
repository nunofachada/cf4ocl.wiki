1\.  [Requirements](#requirements)  
1.1\.  [Software dependencies](#softwaredependencies)  
1.2\.  [Build tools](#buildtools)  
1.3\.  [Installing the requirements](#installingtherequirements)  
2\.  [Build from source](#buildfromsource)  
2.1\.  [Get cf4ocl](#getcf4ocl)  
2.2\.  [Configure and generate build files](#configureandgeneratebuildfiles)  
2.3\.  [Build cf4ocl from source](#buildcf4oclfromsource)  

<a name="requirements"></a>

## 1\. Requirements

<a name="softwaredependencies"></a>

### 1.1\. Software dependencies

* [GLib](https://developer.gnome.org/glib/), v2.32 or higher
* [An OpenCL implementation](OpenCL implementations)

<a name="buildtools"></a>

### 1.2\. Build tools

* C compiler (_cf4ocl_ has been tested with [GCC](https://gcc.gnu.org/), 
[Clang](http://clang.llvm.org/) and 
[MSVC](http://msdn.microsoft.com/en-us/vstudio/hh386302.aspx)).
* [CMake](http://www.cmake.org/)
* [Git](http://git-scm.com/) (optional, for cloning and version checking)

<a name="installingtherequirements"></a>

### 1.3\. Installing the requirements

The following table describes, for several OSes, the package names or 
binary locations of the libraries and tools used for building _cf4ocl_ 
from source:

| Dependency / tool  | Debian/Ubuntu     | Fedora/CentOS  | OS X | Windows |
| ------------------ | ----------------- | -------------- | ---- | ------- |
| GLib               | _libglib2.0-dev_ package         |  _glib2-devel_ package            | _glib_ [homebrew](http://brew.sh/) formula |  GTK+ 3.x [32](http://www.gtk.org/download/win32.php) or/and [64](http://www.gtk.org/download/win64.php)-bit all-in-one bundles |
| OpenCL             | _ocl-icd-opencl-dev_ package or [an OpenCL SDK](OpenCL implementations) | _opencl-headers_ and _ocl-icd-devel_ packages or [an OpenCL SDK](OpenCL implementations) | Included with OS | [An OpenCL SDK](OpenCL implementations) |
| C compiler         | _build-essential_ package | _gcc_ and _make_ packages | Install [Xcode](https://developer.apple.com/xcode/) from the app store | [MinGW](http://www.mingw.org/) and/or [MinGW-w64](http://mingw-w64.sourceforge.net/) or [Visual Studio](http://msdn.microsoft.com/en-us/vstudio/aa718325.aspx) |
| CMake              | _cmake-qt-gui_ and _cmake-curse-gui_ packages | _cmake_ and _cmake-gui_ packages | [CMake OS X binaries](http://www.cmake.org/download/) | [CMake Windows binaries](http://www.cmake.org/download/) |
| Git (optional)     | _git_ package                                | _git_ package                        | Included with [Xcode](https://developer.apple.com/xcode/) | [Git Windows binaries](http://git-scm.com/downloads) |

Documentation dependencies and build options and are discussed in 
[another page](Build docs).

<a name="buildfromsource"></a>

## 2\. Build from source

<a name="getcf4ocl"></a>

### 2.1\. Get cf4ocl

If **git** is installed, clone _cf4ocl_ into your work folder:

    $ git clone https://github.com/FakenMC/cf4ocl.git

Otherwise, [download](https://github.com/FakenMC/cf4ocl/archive/master.zip)
the source code, and unzip to the desired folder.

<a name="configureandgeneratebuildfiles"></a>

### 2.2\. Configure and generate build files

Run the CMake GUI. Point the source code location to the cloned 
or downloaded folder. Specify where to build the binaries as a folder
of your choice (should not be the same as the source code location; 
it's usually a folder named `build` inside that location).

Press the 'Configure' button and specify the desired generator (e.g. 
Unix Makefiles, Xcode, Visual Studio, etc.). If all goes well, CMake is
able to find the required dependencies. If not, you'll have to provide
this information. The remaining build options can be changed from this
menu. The defaults are usually OK, but browse through them to confirm. 
For example, it's a good idea to disable the `USE_PKGCONFIG` option on 
Windows. Press 'Configure' again, and then press 'Generate'.

Alternatively use the CMake text interface, `ccmake`, or the CMake
command-line interface, `cmake`. Manually create the `build` 
folder and `cd` into it. Then invoke `cmake` or `ccmake`, specifying the
desired generator and the source code location. If you created the 
`build` folder inside the source code location and want to use the
"Unix Makefiles" generator, `cmake` and `ccmake` would be invoked like
this, respectively:

    $ cmake -G "Unix Makefiles" ..
    $ ccmake -G "Unix Makefiles" ..
    
The `ccmake` text interface mimics the CMake GUI, and follows a similar
usage pattern. With `cmake`, build options must either be specified when
invoking the command itself (using the `-D` option), or by specifying 
wizard mode with the `-i` option.

<a name="buildcf4oclfromsource"></a>

### 2.3\. Build cf4ocl from source

If the selected generator is a command-line tool (e.g. Make or Ninja),
simply invoke it within the `build` folder. For example, for the "Unix
Makefiles" generator, `cd` into the build folder and run `make`.

If the selected generator is a GUI program such as Eclipse, Xcode or
Visual Studio, run the program and open the generated project file 
located within the `build` folder. Then build the project in the usual
way.

At this time, and without installing _cf4ocl_ you can run the tests,
examples or utilities, which are in the `./src/tests`, `./src/examples` 
and `./src/utils` folders, respectively. If a library not found error
occurs, make sure the executables can find the _cf4ocl_ shared library
(and the remaining dependencies, OpenCL and Glib). For example, if
using the "Unix Makefiles" generator, prepend 
`LD_LIBRARY_PATH=$LD_LIBRARY_PATH:./src/cf4ocl2` to the binary location,
e.g.:

    $ LD_LIBRARY_PATH=$LD_LIBRARY_PATH:./src/cf4ocl2/ ./src/examples/canon

`cf4ocl` can be installed to the location specified in the
`CMAKE_INSTALL_PREFIX` CMake variable by building the `install` target 
(which defaults to a system-wide location). For example, if using the 
"Unix Makefiles" generator, installation of _cf4ocl_ to a system-wide 
location can be accomplished by running the following command:

    $ sudo make install

To make sure the _cf4ocl_ library is found when building client code, 
it may be necessary to run additional commands depending on the OS. For
Linux this would consist of typing the command `sudo ldconfig`, assuming
the _cf4ocl_ is installed system-wide; on Windows, the _cf4ocl_ DLL
should be registered with `regsvr32.exe`. 

To uninstall _cf4ocl_ remove the files listed in the 
`install_manifest.txt` file which is created in the `build` folder.

