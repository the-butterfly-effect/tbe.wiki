
We used the following configuration to build TBE for MacOSX:
* Mac OS X Yosemite 10.10.5 64-bit
* XCode 7.1.0, with clang 7.0.0
* Qt 4.8.7  qt-opensource-mac-4.8.7.dmg

Note: currently the build doesn't work on El Capitan using a standard Qt 4.8.7 install, see the information at the bottom.

Note 20151213: commit 112938cbea207745139b109f2797b05a399ebb35 restructures the layout of files, this currently breaks the Mac OS X build. This should be resolved within a week. For a build on Mac OS X commit b98e61ccb58133d50d32e660b1bb1ee0080c7427 can be used of December 17, that's known to succeed.

## Configuration
Install the above packages.

## Building for local run
### Compilation
Just run:

    make clean
    make

### Running locally
Just type:

    ./tbe

## Building for packaging
It will (once done) be as simple as:

    cd build
    make package

This will generate a tgz file containing everything that should go into the bundle.

## Mac OS X 10.11.2 (El Capitan) build problem

After upgrading to Mac OS X 10.11.2 (El Capitan) the released package for Qt 4.8.7 used above didn't work anymore. Also a build from source didn't work. A lot of APIs are not available anymore, see https://developer.apple.com/library/mac/documentation/GraphicsImaging/Reference/ColorSync_Manager/index.html#//apple_ref/c/func/CMCloseProfile

So in order to get 4.8.7 to work on El Capitan the Qt source needs to be patched. Might be smarter to move to Qt 5 than to use a modified version of 4.8.7 because you also need to make sure it works on a couple of older Mac OS X versions and we make it harder for other developers to build TBE from source.

https://www.macports.org provides a patched 4.8.7 that can be build. After installing of macports use:
sudo port install qt4-mac
This builds and installs into the directory /opt/local/libexec/qt4
Make sure that qmake can be found and build:
PATH=/opt/local/libexec/qt4/bin:$PATH make clean all

## TODO:
* how to convert the tgz to the actual bundle.