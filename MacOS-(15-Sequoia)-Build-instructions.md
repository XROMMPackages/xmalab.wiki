# Building/compiling

Install homebrew

`Brew install git`

`Brew install node` (you'll need this for create-dmg, with npm install –g create-dmg

`npm install -g appdmg `  

Install the following dependencies:

QT6: https://download.qt.io/archive/qt/6.9/6.9.1/

OpenCV 4.12: https://opencv.org/releases/

Glew: https://glew.sourceforge.net/ (static)

Levmar: https://users.ics.forth.gr/~lourakis/levmar/

Quazip: https://quazip.sourceforge.net/

Even though opencv and quazip bring qt with brew, you need the manually installed versions or you end up in symlink hell

To install Qt, sign up for a free qt account and download the installer.  note that because QT is the worst, it may not work on macos just running the online installer as is, because for some reason the defaults don't find the remote repositories correctly.

run the installer with:

`qt-online-installer-macOS-x64-4.10.0.app/Contents/MacOS/qt-online-installer-macOS-x64-4.10.0 --mirror http://www.nic.funet.fi/pub/mirrors/download.qt-project.org`

install and build quazip, opencv, manually.

get some tools with brew:

`brew install glew python git`

Install levmar manually or with Brew.  If using Brew:

`Brew install lapack`

That gives you some exports you need to run, or put in your shell config:
`  export LDFLAGS="-L/opt/homebrew/opt/lapack/lib"`
  `export CPPFLAGS="-I/opt/homebrew/opt/lapack/include"`

Installing levmar: Download from link above, then in compiler.h add in #include <math.h> and change #define LM_FINITE finite to 'isfinite' (for gcc compiler)
Then in the makefile, change LAPACKLIBS to = -framework Accelerate
Then make and put it wherever.

Then you need to add, in cmake-gui advanced mode, 
CMAKE_EXE_LINKER_FLAGS –framework Accelerate

CMAKE_PREFIX_PATH
/Users/peterfalkingham/Qt/6.9.1/macos/lib/cmake

Make sure all QT folders point to proper install

Add quazip folders

Cmake-gui configure

Add levmar folders

edit -> generate

example cmake:

<img width="774" height="919" alt="image" src="https://github.com/user-attachments/assets/0ea9002a-47bf-4985-859b-2063b96f97b5" />

Then go into Build and run

`make -j 10 ` (or however many cores you want to use)


# Deployment

Absolute mare on MacOS.

Cd to build

`/Users/peterfalkingham/Qt/6.9.3/macos/bin/macdeployqt6 XMALab.app \
  -verbose=3 \
  -always-overwrite \
  -plugins=platforms,imageformats,printsupport,styles \
  -codesign=-`  (note - change to wherever you installed QT)

`codesign --deep --force --verify --verbose --sign - XMALab.app   `  Unless you have an apple developer account in which case there's a better way

### make the DMG:

`appdmg ../../deployment/MAC/xmalab.json XMALAB_2.2.x.dmg`




