## Cloning the project

Make sure that when cloning the project you use `git clone --recurse-submodules` or run `git submodule init` and `git submodule update` to clone the [iaito_win32](https://github.com/mrexodia/iaito_win32) submodule.

## Setting up Qt 5.3.2

It is advised to use [Qt 5.3.2](https://download.qt.io/archive/qt/5.3/5.3.2) to compile on Windows. Install one of the packages (MinGW or MSVC) before you start.

## Building with Qt Creator

See [Adding Kits](http://doc.qt.io/qtcreator/creator-targets.html) for documentation on how to setup Qt kits (this works for both MinGW and MSVC). Once you have set up a kit simply open `Iaito.pro`, select a kit and compile.

## Building with Visual Studio

To build with Visual Studio run the following commands from the Iaito root:

```batch
set PATH=%PATH%;c:\Qt\qt-5.3.2-msvc2013-x86\5.3\msvc2013\bin
mkdir build-msvc2013
cd build-msvc2013
qmake -spec win32-msvc2013 -tp vc ../src
```

You can now open `Iaito.vcxproj` in whatever Visual Studio 2013.

## Running Iaito

To run you have to execute `Iaito.exe` from the folder that contains `radare2.exe` (**make sure to use the [same version](https://github.com/mrexodia/iaito_win32/releases) you used to compile!**):

```batch
set PATH=%PATH%;c:\Qt\qt-5.3.2-msvc2013-x86\5.3\msvc2013\bin
set PATH=%PATH%;c:\CodeBlocks\iaito\build-Iaito-Desktop_Qt_5_3_2_MSVC2013_32bit-Debug\debug
cd c:\radare2-w32-1.4.0-git
Iaito.exe
```

This should open the GUI. Typing `?d call` in the command bar should show you:

> calls a subroutine, push eip into the stack (esp)

![windows screenshot](https://i.imgur.com/BPKSSZY.png)