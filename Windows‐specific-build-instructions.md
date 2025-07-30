
# Windows specific build instructions

Install visual studio tools, and cmake.

Install the following dependencies:

QT6: https://download.qt.io/archive/qt/6.9/6.9.1/  (if you install with vcpkg tools, you don't need to sign up with an account)

OpenCV 4.12: https://opencv.org/releases/

Glew: https://glew.sourceforge.net/ (static)

Levmar: https://users.ics.forth.gr/~lourakis/levmar/

Quazip: https://quazip.sourceforge.net/

All of these can be installed with the command vcpkg, but this will install many many gigabytes of dependencies.

Open cmkae-gui, set source and build directory

Set toolchain in cmake when first pressing configure to vcpkg.cmake ("D:\vcpkg\scripts\buildsystems\vcpkg.cmake")

Press configure, and adjust parameters as you go until all done, then hit generate.  As an example, my cmake profile looks like this by the end, where my packages are installed by vcpkg to a folder on D:

| **Variable**                             | **Value**                                                                                   |
|------------------------------------------|---------------------------------------------------------------------------------------------|
| `CMAKE_CONFIGURATION_TYPES`             | `Debug;Release;MinSizeRel;RelWithDebInfo`                                                  |
| `CMAKE_INSTALL_PREFIX`                  | `D:/vcpkg/installed/x64-windows\`                                                          |
| `CMAKE_PREFIX_PATH`                     | `D:/vcpkg/installed/x64-windows/include`                                                   |
| `GLEW_DIR`                              | `D:/vcpkg/installed/x64-windows-static/share/glew`                                         |
| `LEVMAR_INCLUDE_DIR`                    | `D:/vcpkg/installed/x64-windows/include/levmar`                                            |
| `LEVMAR_LIBRARY`                        | `D:/vcpkg/installed/x64-windows/debug/lib/levmar.lib`                                      |
| `MY_INCLUDE_DIR`                        | `D:/vcpkg/installed/x64-windows/include`                                                   |
| `MY_LIBRARY_DIR`                        | `D:/vcpkg/installed/x64-windows/lib`                                                       |
| `OpenCV_DIR`                            | `D:/vcpkg/installed/x64-windows/share/opencv4/../opencv4`                                  |
| `Protobuf_DIR`                          | `D:/vcpkg/installed/x64-windows/share/protobuf`                                            |
| `Protobuf_PROTOC_EXECUTABLE`           | `D:/vcpkg/installed/x64-windows/tools/protobuf/protoc.exe`                                 |
| `QT_ADDITIONAL_HOST_PACKAGES_PREFIX_PATH` | `D:/vcpkg/installed/x64-windows/include/QuaZip-Qt6-1.4/quazip`                         |
| `QT_ADDITIONAL_PACKAGES_PREFIX_PATH`   | `D:/vcpkg/installed/x64-windows/lib/quazip1-qt6.lib`                                       |
| `QUAZIP_INCLUDE_DIR`                    | `D:/vcpkg/installed/x64-windows/share/Qt6Concurrent`                                       |
| `QUAZIP_LIBRARIES`                      | `D:/vcpkg/installed/x64-windows/share/Qt6CoreTools`                                        |
| `Qt6Concurrent_DIR`                     | `D:/vcpkg/installed/x64-windows/share/Qt6Core`                                             |
| `Qt6CoreTools_DIR`                      | `D:/vcpkg/installed/x64-windows/share/Qt6EntryPointPrivate`                                |
| `Qt6Core_DIR`                           | `D:/vcpkg/installed/x64-windows/share/Qt6GuiTools`                                         |
| `Qt6EntryPointPrivate_DIR`             | `D:/vcpkg/installed/x64-windows/share/Qt6Gui`                                              |
| `Qt6GuiTools_DIR`                       | `D:/vcpkg/installed/x64-windows/share/Qt6OpenGLWidgets`                                    |
| `Qt6Gui_DIR`                            | `D:/vcpkg/installed/x64-windows/share/Qt6OpenGL`                                           |
| `Qt6OpenGLWidgets_DIR`                  | `D:/vcpkg/installed/x64-windows/share/Qt6PrintSupport`                                     |
| `Qt6OpenGL_DIR`                         | `D:/vcpkg/installed/x64-windows/share/Qt6WidgetsTools`                                     |
| `Qt6PrintSupport_DIR`                   | `D:/vcpkg/installed/x64-windows/share/Qt6Widgets`                                          |
| `Qt6WidgetsTools_DIR`                   | `D:/vcpkg/installed/x64-windows/share/Qt6`                                                 |
| `Qt6Widgets_DIR`                        | `D:/vcpkg/installed/x64-windows/share/Qt6`                                                 |
| `Qt6_DIR`                               | `D:/vcpkg/installed/x64-windows/share/Qt6`                                                 |
| `Tiff_DIR`                              | `Tiff_DIR-NOTFOUND`                                                                        |
| `VCPKG_APPLOCAL_DEPS`                   | `D:/vcpkg/installed`                                                                       |
| `VCPKG_INSTALLED_DIR`                   | `D:/vcpkg/installed`                                                                       |
| `VCPKG_MANIFEST_DIR`                    | `D:/vcpkg/installed`                                                                       |
| `VCPKG_MANIFEST_MODE`                   | `D:/vcpkg/installed`                                                                       |
| `VCPKG_PREFER_SYSTEM_LIBS`              | `D:/vcpkg/installed`                                                                       |
| `VCPKG_SETUP_CMAKE_PROGRAM_PATH`        | `D:/vcpkg/installed`                                                                       |
| `VCPKG_TARGET_TRIPLET`                  | `x64-windows`                                                                              |
| `VCPKG_TRACE_FIND_PACKAGE`              | `D:/vcpkg/installed/x64-windows/tools/Qt6/bin/windeployqt.exe`                             |
| `WINDEPLOYQT_EXECUTABLE`                | `D:/vcpkg/installed/x64-windows/tools/Qt6/bin/windeployqt.exe`                             |
| `WITH_CONSOLE`                          | `C:/Windows/System32/WindowsPowerShell/v1.0/powershell.exe`                                |

Don't forget to set MY_INCLUDE_DIR and MY_LIBRARY_DIR - it won't complain if they are blank until you compile.

You can then either open the XMALab.sln file in Visual Studio, and build there, or you can use the command line with:

` msbuild XMALab.sln /p:Configuration=Release /p:Platform=x64 /m`

You then need to copy the 'platforms' folder from your Qt install into the bin directory where the new xmalab.exe executable resides.

then use [NSIS](https://nsis.sourceforge.io/Main_Page) to run the script located in deployment/windows to create an installer.

