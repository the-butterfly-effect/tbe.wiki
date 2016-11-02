
We used the following configuration to build TBE for OS X:
* macOS Sierra 10.12.1 64-bit
* Compiler: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/c++ --version
  Apple LLVM version 8.0.0 (clang-800.0.42.1)
  Target: x86_64-apple-darwin16.1.0
  Thread model: posix
* Qt 5.7.0
* cmake                          3.6.2           HomeBrew
* expat                          @2.2.0          textproc/expat
* gettext                        @0.19.8.1       devel/gettext
* libiconv                       @1.14           textproc/libiconv
* ncurses                        @6.0            devel/ncurses
* git                            2.10.2          HomeBrew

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
See [Improve OS X support #226](https://github.com/the-butterfly-effect/tbe/issues/226)