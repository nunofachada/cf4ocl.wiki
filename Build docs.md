The _cf4ocl_ build process can automatically generate the framework's
documentation if the required tools are installed. At this time, the
following documentation output formats are tested:

* HTML
* PDF (via Latex)
* Man pages (Linux/OSX only)

The following table describes, for several OSes, the package names or 
binary locations of the tools used for building _cf4ocl_ documentation:

| Dependency / tool  | Debian/Ubuntu/Fedora/CentOS | OS X                                           | Windows                                                                        |
| ------------------ | --------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------ |
| Doxygen (>= 1.8.3) | _doxygen_ package           | _doxygen_ [homebrew](http://brew.sh/) formula  | [Doxygen Windows binaries](http://www.stack.nl/~dimitri/doxygen/download.html) |
| Latex              | _texlive_ package           | [MacTeX](https://tug.org/mactex/)              | [MiKTeX](http://miktex.org/)                                                   |
| Graphviz           | _graphviz_ package          | _graphviz_ [homebrew](http://brew.sh/) formula | [Graphviz Windows binares](http://www.graphviz.org/Download_windows.php)       |

**TODO:** How to build the docs




