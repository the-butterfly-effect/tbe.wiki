# Building TBE for Windows

This page describes how to build TBE for Windows 7, x86_64 from source.
It should be similar to build for Windows 8 or 10. However, to make sure that everything works for all platforms, we build on Windows 7. This page only discusses the 64-bit version. If we ever decide to build a 32-bit version, this page needs updates.

For now, this page is a work-in-progress: the original wiki page on Sourceforge.net was lost when sf decided to just throw away all custom pages.

## Installing various packages
Install the following packages:
 * from [7-zip.org](7-zip.org), download and install 7-zip: `7z1507-x86.exe`
 * from the mingw-w64 project on sf.net, download, extract and install `i686-4.8.2-release-posix-dwarf-rt_v3-rev3.7z`
 * from [qt.io](qt.io): download and install `qt-opensource-windows-x86-mingw482-4.8.6-1.exe`
 * also from [qt.io](qt.io): download and install `qt-creator-opensource-windows-x86-3.5.0.exe`
 * from [git-scm.com](git-scm.com): download and install git-2.5.3-64-bit.exe
 * from [cmake.org](cmake.org): download and install `[https://cmake.org/files/v3.3/cmake-3.3.2-win32-x86.exe](cmake-3.3.2-win32-x86.exe)`

## getting the source code
To download the source code, do the following:
 * Start the git GUI.
 * Select _Clone Existing Repository_
 * Enter `https://github.com/kaa-ching/tbe.git` as _Source Location_
 * Enter `C:\TBE` as _Target Directory_
 * Click the _Clone_ button
 * It will take a while, but the application will complete the cloning and the real Git GUI appears. If you take the Windows Explorer, you'll also see that the `C:\TBE` directory is now filled with files.

## configuring
TODO:
 * setup cmake

To configure and build the source code, do the following:
 * Start QT Creator.
 * Click _Open Project_.
 * Browse to the source code 

## building

## packaging
