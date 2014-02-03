* Download and install [MinGW](http://www.mingw.org/)
* Download and install [Git](http://git-scm.com/download/win)
* Download [OpenCL headers](http://www.khronos.org/registry/cl/) into C:\MinGW\include\CL (assuming MinGW was installed in the C:\MinGW folder)
* Download [GLib all-in-one bundle](http://www.gtk.org/download/win32.php), and install using this [tutorial](http://www.gtk.org/download/win32_tutorial.php)
* Clone _cf4ocl_ into your work folder, go to _cf4ocl_ folder
* Run `make CLLIBDIR=-LC:/Windows/System32` (this assumes that OpenCL.dll is in the C:\Windows\System32 folder)