### Unit tests

Unit tests for the _cf4ocl_ functions and macros are implemented using the GLib
[testing][glib-test] framework.

After [building _cf4ocl_ from source][build-source] a number of test executables
are placed in the `tests/lib` folder within the build directory. These
executables can be invoked directly one by one, or can be invoked simultaneously
using the [gtester] tool, e.g.:

`$ gtester -k ./test/lib/test_*`

The `-k` switch orders [gtester] to keep running tests even if a test fails. The
tests are exaustive and have uncovered a number of [bugs] in several
[OpenCL implementations].

Since many [OpenCL implementations] report a large number of memory leaks, it
can become difficult to detect leaks in _cf4ocl_. For this purpose, most tests
can be executed against the provided [OpenCL stub]. This stub provides one
platform with four devices, and implements most of the functionality of a real
OpenCL implementation, with the notable exception of actually compiling and
executing kernels. Most importantly, the stub allocates and deallocates memory
as expected, for example when creating and destroying a context with the
[clCreateContext()][context-create] and [clReleaseContext()][context-release]
functions, respectively. The `TESTS_USE_OPENCL_STUB` option in the CMake
build configuration defines whether the tests are compiled against the stub or
against the OpenCL ICD or library.

The device to be used in most tests can be defined with the `TESTS_DEVICE_INDEX`
build option. This definition can be overridden with the `CCL_TEST_DEVICE_INDEX`
environment variable. For example, the following command runs the tests against
device #2:

`$ CCL_TEST_DEVICE_INDEX=2 gtester -k ./test/lib/test_*`

The index of all devices present in the system can be determined with the
`ccl_devinfo` utility:

`./src/utils/ccl_devinfo -o`

### Command-line utilities tests

Tests for the command-line utilities, [ccl_c] and [ccl_devinfo], are implemented
with the [bats] testing framework.

After [building _cf4ocl_ from source][build-source] the test scripts for the
_cf4ocl_ utilities are placed in the `tests/utils` folder within the build
directory. The tests are performed with the `bats` command:

`$ bats ./test/utils`

The main device used for the utilities tests is specified in the same manner as
in the unit tests, i.e., either in the build configuration and/or as an
environment variable. For example, the following command runs the utilities
tests against device #2:

`$ CCL_TEST_DEVICE_INDEX=2 bats ./test/utils`

On Windows, within the [MSYS2] shell, the `bats` command may have to be invoked
as `/usr/local/libexec/bats`.

### Debugging flags and environment variables

* Debug builds and `DEBUG_OBJ_LIFETIME`
* Debug with `G_MESSAGES_DEBUG`
* `G_DEBUG=gc-friendly G_SLICE=always-malloc`

[bats]: https://github.com/sstephenson/bats "Bats: Bash Automated Testing System"
[build-source]: Build-and-install-from-source#buildfromsource "Build and install from source"
[bugs]: OpenCL-bugs.md "Bugs in OpenCL implementations"
[ccl_c]: https://github.com/fakenmc/cf4ocl/blob/master/src/utils/ccl_c.c "ccl_c"
[ccl_devinfo]: https://github.com/fakenmc/cf4ocl/blob/master/src/utils/ccl_devinfo.c "ccl_devinfo"
[context-create]: https://www.khronos.org/registry/cl/sdk/2.1/docs/man/xhtml/clCreateContext.html "clCreateContext()"
[context-release]: https://www.khronos.org/registry/cl/sdk/2.1/docs/man/xhtml/clReleaseContext.html "clReleaseContext()"
[gtester]: https://developer.gnome.org/glib/stable/gtester.html "GTester"
[glib-test]: https://developer.gnome.org/glib/stable/glib-Testing.html "GLib Testing Framework"
[MSYS2]: https://msys2.github.io/ "MSYS2"
[OpenCL implementations]: OpenCL-implementations.md "OpenCL implementations"
[OpenCL stub]: https://github.com/fakenmc/cf4ocl/tree/master/tests/lib/ocl_stub "OpenCL stub"
