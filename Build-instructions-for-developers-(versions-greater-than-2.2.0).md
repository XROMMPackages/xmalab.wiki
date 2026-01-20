XMALab requires a compiler with C++11 support. In addition several liraries are needed. Please download and install the following libraries

* [Qt6](https://download.qt.io/archive/qt/6.9/6.9.1/) (version 6.9.1)
* [OpenCV4](http://opencv.org/downloads.html/) (version 4.12)
* [GLEW](http://glew.sourceforge.net/) (version 2.1.0, _requires static libs_)
* [Levmar](http://users.ics.forth.gr/~lourakis/levmar/) (version 2.6)
* [QUAZIP ](http://quazip.sourceforge.net/) (version 1.0.0)

After the libraries have been installed XMALAB can be compiled and setup using [CMAKE](https://cmake.org/).

When running cmake you will have to set the properties for levmar, quazip and glew. 

Set:

* LEVMAR_INCLUDE_DIR to the folder containing the levmar headers (lm.h) 
* LEVMAR_LIBRARY to the levmar library file, e.g. liblevmar.a, liblevmar.so or lemar.lib
* QUAZIP_INCLUDE_DIR to the folder containing the quazip headers (quazip.h)
* QUAZIP_LIBRARY to the levmar library file, e.g. libquazip.a, libquazip.so or quazip.lib
* QUAZIP_ZLIB_INCLUDE_DIR to the folder containing the ZLib header (zlib.h)
* GLEW_INCLUDE_DIR to the folder containing the glew headers (glew.h)
* GLEW_STATIC_LIBRARY_DEBUG ans GLEW_STATIC_LIBRARY_RELEASE to the glew library file, e.g. libglew.a, libglew.so or glew.lib (or glew32.lib)

OpenCV and Qt should be detected automatically. If you encounter problems with OpenCV set the OpenCV_DIR to the folder containing OpenCVConfig.cmake

More detailed instructions are available [for Windows](https://github.com/XROMMPackages/xmalab/wiki/Windows%E2%80%90specific-build-instructions), [MacOS](https://github.com/XROMMPackages/xmalab/wiki/MacOS-(15-Sequoia)-Build-instructions), and [Linux (Fedora)](https://github.com/XROMMPackages/xmalab/wiki/Linux-(Fedora-43)-build-instructions)

If you encounter problems compiling XMALAB please contact  [p.l.falkingham@ljmu.ac.uk](mailto://p.l.falkingham@ljmu.ac.uk) for versions after 2.2.0

