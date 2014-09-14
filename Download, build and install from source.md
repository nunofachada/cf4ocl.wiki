1\.  [Requirements](#requirements)  
1.1\.  [Software dependencies](#softwaredependencies)  
1.2\.  [Build tools](#buildtools)  
2\.  [Linux](#linux)  
3\.  [Windows](#windows)  
3.1\.  [Using MingGW](#usingminggw)  
3.2\.  [Using Visual Studio](#usingvisualstudio)  
4\.  [MacOSX](#macosx)  

<a name="requirements"></a>

## 1\. Requirements

<a name="softwaredependencies"></a>

### 1.1\. Software dependencies

* [GLib](https://developer.gnome.org/glib/), v2.32 or higher
* [An OpenCL implementation](OpenCL implementations)

<a name="buildtools"></a>

### 1.2\. Build tools

* C compiler ([GCC](https://gcc.gnu.org/) is _cf4ocl_ reference compiler)
* [CMake](http://www.cmake.org/)
* [Git](http://git-scm.com/) (optional, for cloning and version checking)
* [Doxygen](http://www.doxygen.nl/), v1.8.3 or higher (optional, for building documentation)

<a name="linux"></a>

## 2\. Linux

The required dependencies and tools can be installed from the
repositories of most recent distros. The following table describes the
package names for each of the libraries and tools used for building
_cf4ocl_ from source:

| Dependency / tool  | Debian/Ubuntu package names        | Fedora/CentOS package names  |
| ------------------ | ---------------------------------- | ---------------------------- |
| GLib               | libglib2.0-dev                     | glib2 glib2-devel            |
| OpenCL             | ocl-icd-opencl-dev                 | opencl-headers ocl-icd-devel |
| GCC / Make         | build-essential                    | gcc gcc-c++                  |
| CMake              | cmake cmake-qt-gui cmake-curse-gui | cmake cmake-gui              |
| Git (optional)     | git                                | git                          |
| Doxygen (optional) | doxygen                            | doxygen                      |

If any of the required dependency or tool is not available in the
distro repositories, follow the instructions to download and install
from source.

If **git** is installed, clone _cf4ocl_ into your work folder:

    $ git clone https://github.com/FakenMC/cf4ocl.git

Otherwise, [download](https://github.com/FakenMC/cf4ocl/archive/master.zip)
the source code, and unzip to the desired folder.

At this time, `cd` into the source code folder, and create a new folder
named `build`, and `cd` into it:

    $ cd cf4ocl
    $ mkdir build
    $ cd build

Now run the CMake GUI...

    $ cmake-gui

Make sure the source folder points to the cloned / downloaded folder,
and build folder point to the newly created `build` folder within the
former. This can also be done using the CMake text interface:

    $ ccmake ..

Press the 'Configure' button (GUI) or the 'c' key (text interface). If
using the GUI, select "Unix Makefiles", and if all goes well, CMake is
able to find the required dependencies. If not, you'll have to provide
this information. The remaining build options can be changed from this
menu. The defaults are usually OK. Press 'Configure' or 'c' again, and
then press 'Generate' or 'g'.

The build _cf4ocl_, make sure you're in the `build` folder, and type:

    $ make

At this time, and without installing _cf4ocl_ you can run the tests,
examples or utils, which are in the `./src/tests`, `./src/examples` and
`./src/utils` folders, respectively. If a library not found error,
prepend `LD_LIBRARY_PATH=$LD_LIBRARY_PATH:./src/cf4ocl2` to the command,
e.g.:

    $ LD_LIBRARY_PATH=$LD_LIBRARY_PATH:./src/cf4ocl2/ ./src/examples/canon

You can install `cf4ocl` system-wide with:

    $ sudo make install

To make sure the _cf4ocl_ library is found, run `sudo ldconfig`. To
uninstall _cf4ocl_ remove the files listed in the `install_manifest.txt`
file.

<a name="windows"></a>

## 3\. Windows

<a name="usingminggw"></a>

### 3.1\. Using MingGW

Download and install the required dependencies and tools:

* [CMake](http://www.cmake.org/)
* [MinGW](http://www.mingw.org/)
* [OpenCL headers](http://www.khronos.org/registry/cl/) into `C:\MinGW\include\CL` (assuming MinGW was installed in the C:\MinGW folder)
* An OpenCL SDK which contains an OpenCL static-link library (e.g. OpenCL.lib), such as [AMD APP SDK](http://developer.amd.com/tools-and-sdks/opencl-zone/amd-accelerated-parallel-processing-app-sdk/)
* [GLib all-in-one bundle](http://www.gtk.org/download/win32.php), and install using this [tutorial](http://www.gtk.org/download/win32_tutorial.php)
* [Git](http://git-scm.com/download/win) (optional)

If **git** is installed, clone _cf4ocl_ into your work folder:

    $ git clone https://github.com/FakenMC/cf4ocl.git

Otherwise, [download](https://github.com/FakenMC/cf4ocl/archive/master.zip)
the source code, and unzip to the desired folder.

Run the CMake GUI, then:

1. Choose the _cf4ocl_ folder as the source directory.
2. Chose a new empty folder (e.g. `build`) as the binary  directory.
3. Click "Configure".
3. Specify the location of GLib and OpenCL static-link libraries and headers.
4. Click "Configure" again, then click "Generate".

Run the MSys terminal (bundled with MinGW), `cd` into the `build` folder
you created. If the build folder is in the desktop, the command will be
something like:

    $ cd /c/Users/your_username/Desktop/build

To build _cf4ocl_ run `mingw32-make.exe`. At this time, and without
installing _cf4ocl_ you can run the tests, examples or utils, which are
in the `./src/tests`, `./src/examples` and `./src/utils` folders,
respectively. If a library not found error, copy the `libcf4ocl2.dll`
file from `./src/cf4ocl2` to `.`.

To install _cf4ocl_ for the local user only, run:

    $ mingw32-make.exe install

If you prefer to install to all users, the above command must be run in
an MSys terminal with administrator privileges.

<a name="usingvisualstudio"></a>

### 3.2\. Using Visual Studio

To do

<a name="macosx"></a>

## 4\. MacOSX

Download and install the required dependencies and tools:

* [Xcode](https://developer.apple.com/xcode/), from the appstore.
* [Homebrew](http://brew.sh/)
* GLib, using Homebrew:
    $ brew install pkg-config
    $ brew install glib
* [CMake](http://www.cmake.org)

Then clone or download _cf4ocl_ into your work folder. Run CMake,
and specify the _cf4ocl_ source code folder, and a `build` folder,
usually inside the source folder. Click "Configure" and specify an Xcode
build. Select or change any other build options, and click "Configure"
again, followed by "Generate".

In Xcode, open the _cf4ocl_ project in the `build` folder.
