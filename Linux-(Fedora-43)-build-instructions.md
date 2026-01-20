Assuming a clean install of Fedora 43:

`sudo dnf group install development-tools`

`sudo dnf install git cmake`

`sudo dnf install "qt6*-devel"`

`sudo dnf install opencv-devel`

`sudo dnf install levmar-devel`

`sudo dnf install quazip-qt6 quazip-qt6-devel`

`sudo dnf install glew glew-devel libGLEW`

`git clone https://github.com/XROMMPackages/xmalab.git `

`cd xmalab`

`mkdir build`

change these parts of CMAKELISTS.txt:

`	#find_package(GLEW REQUIRED)`
	`set(GLEW_FOUND TRUE)`
	`set(GLEW_INCLUDE_DIRS "/usr/include")`
	`set(GLEW_LIBRARIES "/usr/lib64/libGLEW.so")`
	`set(GLEW_LIBRARY "/usr/lib64/libGLEW.so")`

`cd build`

cmake-gui

set libraries etc accordingly.


Window borders aren't particularly clean, but it does work:

<img width="1271" height="1050" alt="image" src="https://github.com/user-attachments/assets/abfdd358-e2bb-48c9-b62e-48e709c25a6b" />
