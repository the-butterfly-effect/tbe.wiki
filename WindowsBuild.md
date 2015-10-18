# Building TBE for Windows

This page describes how to build TBE for Windows 7, x86_64 from source.
It should be similar to build for Windows 8 or 10. However, to make sure that everything works for all platforms, we build on Windows 7. This page only discusses the 64-bit version. If we ever decide to build a 32-bit version, this page needs updates.

For now, this page is a work-in-progress: the original wiki page on Sourceforge.net was lost when sf decided to just throw away all custom pages.

:exclamation: TODO: add CPACK=1 to the Windows debug and release setup and adjust below text for that.


## Installing various packages

Note: below are the versions of packages as used by Klaas to build release `0.9.2`. If you are reading this page, probably a few packages have already released newer versions. Apart from Qt, which must remain at version 4.x, all other packages are relatively free in version numbers, so at your preference please pick a later version.

Install the following packages:
 * from [7-zip.org](7-zip.org), download and install 7-zip: `7z1507-x86.exe`
 * from the mingw-w64 project on sf.net, download, extract and install `i686-4.8.2-release-posix-dwarf-rt_v3-rev3.7z`
 * from [qt.io](qt.io): download and install `qt-opensource-windows-x86-mingw482-4.8.6-1.exe`
 * also from [qt.io](qt.io): download and install `qt-creator-opensource-windows-x86-3.5.0.exe`
 * from [git-scm.com](git-scm.com): download and install `git-2.5.3-64-bit.exe`
 * from [cmake.org](cmake.org): download and install `cmake-3.3.2-win32-x86.exe`. You do not need to add cmake to the system PATH or create an icon.
 * from [nsis.sf.net](nsis.sf.net): download and install `nsis-3.0b2-setup.exe`.

## getting the source code
To download the source code, do the following:
 * Start the git GUI.
 * Select _Clone Existing Repository_
 * Enter `https://github.com/kaa-ching/tbe.git` as _Source Location_
 * Enter `C:\TBE` as _Target Directory_
 * Click the _Clone_ button
 * It will take a while, but the application will complete the cloning and the real Git GUI appears. If you take the Windows Explorer, you'll also see that the `C:\TBE` directory is now filled with files.

**TODO:** set tree to a specific tag or branch

## configuring
To configure and build the source code, do the following:
 * Start QT Creator.
 * Click _Open Project_.
 * Browse to the source code (_C:\TBE_). In my case, Qt Creator started moaning about "kits" - but incorrectly about a CMake kit. But it had found CMake, it just hadn't found Qt, compiler and gdb.
   * click on the _Qt versions_ tab
     * click on the _Add..._ button and locate your `qmake` binary (_C:\Qt\4.8.6\bin\qmake.exe_)
     * click _Apply_
   * click on the _Compilers_ tab
     * click on the _Add_ button
     * click on _MinGW_ 
     * there are new fields below the name/type listbox, click the _Browse..._ button of the _Compiler path:_
       * select _C:\mingw32\bin\g++.exe_, this will now also enable a combo box at the bottom for _ABI_.
     * select _Apply_
   * click on the _Debuggers_ tab
     * click on the _Add_ button
     * locate the gdb binary in _C:\mingw32\bin\gdb.exe_
     * click _Apply_
   * if the _Kits_ tab shows a fully workable kit (i.e. no stop sign), click _OK_ and be happy
     * otherwise, click _Add_
     * Name your new config appropriately
     * Click _Apply_
     * _Remove_ the (still wrong) _Default_
     * Click _OK_.
 * As you now have a workable Kit, it should be possible to continue the dialog.
 * Adjust the _Build directory_ to `C:\TBE\build` and click _Next_
 * Click _Run CMake_, it should generate some output and everything should be just fine.
 * Click _Finish_

In order to make sure that after a compile job, Qt also runs the installer job, do the following:
 * in the left column, click on _Projects_
 * in the _Build&Run_ config, search the _build steps_.
 * click the _Add Build Step_ combobutton and select _Make_
 * in the _Targets:_ box, select _install_

## Compiling the source code

### compile Debug version and run internally
To just compile the source code, run the build tool (the hammer in the bottom-left of Qt Creator).
Qt Creator will start compiling, but this will take a while. You might want to click on the _Compile Output_ button at the bottom to show the dialog with the compiler output. Everything should compile as expected and 
install in `C:\usr\`. Oops. We'd better fix that in the future :smile: 



### compile Release version for packaging
TODO

## packaging
To setup packaging, we first have to clone the `all` project target.
 * on the left bar, click on _Projects_
 * After _Edit Build Configuration_, make sure that _all_ is selected.
   * click the _Add_ combobutton and select _Clone Selected_
   * set the name to _packaging_
 * _Add Build Step_ and select _Make_
 * click on _package_

If you now set the right build target _packaging_ and build, cpack will run and run NSIS.
The result should be an installer in the `C:\TBE\build\` directory.

Note that the packaging for now adds two more directories in `C:\`: `share` and `games`, i.e. the subdirectories of the `usr` directory mentioned before. It's a bit of a mess. Sorry about that!

The resulting installer installs into `C:\Program Files(x86)\thebutterflyeffect`, where the executable is in `games\tbe.exe` and everything else inside `share`. It's the same directory  tree structure as used in the deb and rpm packages on Linux.