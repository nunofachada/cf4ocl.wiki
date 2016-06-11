### Unit tests

Unit tests for the _cf4ocl_ functions and macros are implemented using the GLib
[testing](https://developer.gnome.org/glib/stable/glib-Testing.html) framework.
The [gtester](https://developer.gnome.org/glib/stable/gtester.html) is useful
to run these tests.

### Command-line utilities tests

Tests for the command-line utilities are implemented with the
[bats](https://github.com/sstephenson/bats) testing framework.

### To do

* Examples of how to run tests after building _cf4ocl_
* Specify device used in tests (either in compile time or runtime)
* Debug with G_MESSAGES_DEBUG
* With MSYS, invoke BATS with `/usr/local/libexec/bats`
