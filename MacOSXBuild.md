
We used the following configuration to build TBE for MacOSX:
* MacOSX Yosemite 10.10.5 64-bit
* XCode 7.1.0, with clang 7.0.0
* Qt 4.8.7  qt-opensource-mac-4.8.7.dmg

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
It will be as simple as:

    cd build
    make package
