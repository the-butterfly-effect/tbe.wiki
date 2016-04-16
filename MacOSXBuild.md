
We used the following configuration to build TBE for OS X:
* OS X El Capitan 10.11.4 64-bit
* Compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++ --version
  Apple LLVM version 7.3.0 (clang-703.0.29)
  Target: x86_64-apple-darwin15.4.0
  Thread model: posix
* Qt 5.6.0
* cmake                          @3.4.3          devel/cmake
* expat                          @2.1.0          textproc/expat
* gettext                        @0.19.7         devel/gettext
* libiconv                       @1.14           textproc/libiconv
* ncurses                        @6.0            devel/ncurses
* git                            @2.7.1          devel/git

Currently[MacPorts](http://www.macports.org) was used to install the needed libraries, will probably move to [Homebrew](http://brew.sh).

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

This doesn't work at the moment, work in progress.

## TODO:
See [https://github.com/the-butterfly-effect/tbe/issues/45](https://github.com/the-butterfly-effect/tbe/issues/45)