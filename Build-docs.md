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

If these tools are found, a number of CMake options for generating
documentation are made available, namely:

* `DOC_GENERATE_HTML` - Generate HTML documentation
* `DOC_GENERATE_LATEX` - Generate LaTeX documentation
* `DOC_GENERATE_PDF` - Generate PDF documentation (only available if 
`DOC_GENERATE_LATEX` is set to ON and if the `make`, `pdflatex` and 
`makeindex` programs are found); requires a complete LaTeX installation
to work properly
* `DOC_GENERATE_MAN` - Generate man pages (Linux/OSX only)
* `DOC_OPENCL_FUNCTION_URLS` - Add links to the OpenCL API when OpenCL
functions are referenced in the documentation (Linux/OSX only)
* `DOC_EXCLUDE_TESTS` - Don't include tests in the documentation 
(default is ON).

After the CMake configuration process, documentation can be generated
by building the `doc` target. For example, when using the
CMake `Unix Makefiles` generator, the documentation can be generated
with the following command, assuming you're in the `build` folder:

    $ make doc
   
For each `DOC_GENERATE_<format>` variable set to ON, there is a 
corresponding `DOC_INSTALL_<format>` variable. Set it to ON to install 
or package the documentation in the respective format.




