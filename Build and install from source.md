## Requirements

### Software dependencies

* [GLib](https://developer.gnome.org/glib/), v2.32 or higher
* An [OpenCL implementation](OpenCL implementations)

### Build tools

* C compiler (_cf4ocl_ has been tested with [GCC](https://gcc.gnu.org/) and
[Clang](http://clang.llvm.org/)).
* [CMake](http://www.cmake.org/)
* [Git](http://git-scm.com/) (optional, for cloning and version checking)

### Installing the requirements

The following table describes, for several OSes, the package names or
binary locations of the libraries and tools used for building _cf4ocl_
from source:

| Dependency / tool  | Debian/Ubuntu     | Fedora/CentOS  | OS X | Windows |
| ------------------ | ----------------- | -------------- | ---- | ------- |
| GLib               | _libglib2.0-dev_ package         |  _glib2-devel_ package            | _glib_ [homebrew](http://brew.sh/) formula |  Install with [MSYS2](https://msys2.github.io/) (see [Build on Windows](#buildonwindows)) |
| OpenCL             | _ocl-icd-opencl-dev_ package or [an OpenCL SDK](OpenCL implementations) | _opencl-headers_ and _ocl-icd-devel_ packages or [an OpenCL SDK](OpenCL implementations) | Included with OS | [An OpenCL SDK](OpenCL implementations) |
| C compiler         | _build-essential_ package | _gcc_ and _make_ packages | Install [Xcode](https://developer.apple.com/xcode/) from the app store | MinGW and/or MinGW-w64 installed with [MSYS2](https://msys2.github.io/) (see [Build on Windows](#buildonwindows)) |
| CMake              | _cmake-qt-gui_ and _cmake-curse-gui_ packages | _cmake_ and _cmake-gui_ packages | [CMake OS X binaries](http://www.cmake.org/download/) | [CMake Windows binaries](http://www.cmake.org/download/) |
| Git (optional)     | _git_ package                                | _git_ package                        | Included with [Xcode](https://developer.apple.com/xcode/) | [Git Windows binaries](http://git-scm.com/downloads) |

Documentation dependencies and build options and are discussed in
[another page](Build docs).

## Build from source

### Get cf4ocl

If **git** is installed, clone _cf4ocl_ into your work folder:

    $ git clone https://github.com/FakenMC/cf4ocl.git

Otherwise, [download](https://github.com/FakenMC/cf4ocl/archive/master.zip)
the source code, and unzip to the desired folder.

### Configure and generate build files

Run the CMake GUI. Point the source code location to the cloned
or extracted folder. Specify where to build the binaries as a folder
of your choice (should not be the same as the source code location;
it's usually a folder named `build` inside that location).

Press the 'Configure' button and specify the desired generator (e.g.
Unix Makefiles, Xcode, etc.). If all goes well, CMake is able to find the
required dependencies. If not, you'll have to provide this information. The
remaining build options can be changed from this menu. The defaults are usually
OK, but browse through them to confirm. Press 'Configure' again, and then press
'Generate'.

Alternatively, use the CMake text interface, `ccmake`, or the CMake
command-line interface, `cmake`. Manually create the `build`
folder and `cd` into it. Then invoke `cmake` or `ccmake`, specifying the
desired generator and the source code location. If you created the
`build` folder inside the source code location and want to use the
"Unix Makefiles" generator, `cmake` and `ccmake` would be invoked like
this, respectively:

    $ cmake -G "Unix Makefiles" ..
    $ ccmake -G "Unix Makefiles" ..

The `ccmake` text interface mimics the CMake GUI, and follows a similar
usage pattern, but it isn't available on some systems. With `cmake`, build
options must either be specified when invoking the command itself (using the
`-D` option), or by specifying wizard mode with the `-i` option.

### Build cf4ocl from source

If the selected generator is a command-line tool (e.g. Make or Ninja),
simply invoke it within the `build` folder. For example, for the "Unix
Makefiles" generator, `cd` into the build folder and run `make`.

If the selected generator is a GUI program such as Eclipse or Xcode, run the
program and open the generated project file located within the `build` folder.
Then build the project in the usual way.

At this time, and before installing _cf4ocl_, you can run the [tests](Testing),
examples or utilities, which are in the `./tests`, `./src/examples` and
`./src/utils` folders, respectively. If a "library not found" or similar error
occurs, make sure the executables can find the _cf4ocl_ shared library and the
remaining dependencies, OpenCL and Glib). For example, if using the "Unix
Makefiles" generator, prepend `LD_LIBRARY_PATH=$LD_LIBRARY_PATH:./src/cf4ocl2`
to the program invocation, e.g.:

    $ LD_LIBRARY_PATH=$LD_LIBRARY_PATH:./src/lib/ ./src/examples/canon

_cf4ocl_ can be installed to the location specified in the
`CMAKE_INSTALL_PREFIX` CMake variable (which defaults to a system-wide location)
by building the `install` target. For example, if using the "Unix Makefiles"
generator, installation of _cf4ocl_ to a system-wide location can be
accomplished by running the following command:

    $ sudo make install

To make sure the _cf4ocl_ library is found by third-party code, it may be
necessary to run additional commands depending on the OS. For Linux this would
consist of typing the command `sudo ldconfig`, assuming _cf4ocl_ is installed
system-wide; on Windows, the _cf4ocl_ DLL should be registered with
`regsvr32.exe`.

To uninstall _cf4ocl_ remove the files listed in the
`install_manifest.txt` file which is created in the `build` folder.

<a name="buildonwindows"></a>

### Build on Windows

Windows builds of _cf4ocl_ are performed with MinGW and/or MinGW-w64. Builds
with Visual Studio are not directly supported, but you're welcome to try. The
following steps are required to prepare your Windows installation for building
_cf4ocl_:

1. Install [MSYS2](https://msys2.github.io/)
2. Install GLib using MSYS
3. Install GCC toolchain using MSYS

I will update this guide with more detailed steps soon.
