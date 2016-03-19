
We used the following configuration to build TBE for MacOSX:
* Mac OS El Capitan 10.11.3 64-bit
* Compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++ --version
  Apple LLVM version 7.0.2 (clang-700.1.81)
  Target: x86_64-apple-darwin15.3.0
  Thread model: posix
* Qt 5.6.0
* cmake                          @3.4.3          devel/cmake
* expat                          @2.1.0          textproc/expat
* gettext                        @0.19.7         devel/gettext
* libiconv                       @1.14           textproc/libiconv
* ncurses                        @6.0            devel/ncurses
* git                            @2.7.1          devel/git

Currently macports was used to install the needed libraries, will probably move to home-brew.

## Configuration
Install the above packages.

## Building for local run
### Compilation
Just run:

    make distclean all

### Running locally
Just type:

    ./`pwd`/build/installprefix/tbe.app/Contents/MacOS/tbe

Or double click `pwd`/build/installprefix/tbe.app

You can copy this to e.g. the Applications folder.

## Building for packaging
It will (once done) be as simple as:

    cd build
    make package

This will generate a tgz file containing everything that should go into the bundle. This doesn't work at the moment, work in progress.

## TODO:
See https://github.com/kaa-ching/tbe/issues/45