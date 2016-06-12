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

Tests for the command-line utilities are implemented with the [bats] testing
framework.

* Examples of how to run tests after building _cf4ocl_
* With MSYS, invoke BATS with `/usr/local/libexec/bats`
* Specify device used in tests (either in compile time or runtime)

### Debugging flags and environment variables

* Debug builds and `DEBUG_OBJ_LIFETIME`
* Debug with `G_MESSAGES_DEBUG`
* `G_DEBUG=gc-friendly G_SLICE=always-malloc`

[bats]: https://github.com/sstephenson/bats "Bats: Bash Automated Testing System"
[build-source]: Build-and-install-from-source#buildfromsource "Build and install from source"
[bugs]: OpenCL-bugs.md "Bugs in OpenCL implementations"
[context-create]: https://www.khronos.org/registry/cl/sdk/2.1/docs/man/xhtml/clCreateContext.html "clCreateContext()"
[context-release]: https://www.khronos.org/registry/cl/sdk/2.1/docs/man/xhtml/clReleaseContext.html "clReleaseContext()"
[gtester]: https://developer.gnome.org/glib/stable/gtester.html "GTester"
[glib-test]: https://developer.gnome.org/glib/stable/glib-Testing.html "GLib Testing Framework"
[OpenCL implementations]: OpenCL-implementations.md "OpenCL implementations"
[OpenCL stub]: https://github.com/fakenmc/cf4ocl/tree/master/tests/lib/ocl_stub "OpenCL stub"
