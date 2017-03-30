## Setting up Qt 5.3.2

It is advised to use [Qt 5.3.2](https://download.qt.io/archive/qt/5.3/5.3.2) to compile on Windows. Install one of the packages (MinGW or MSVC) before you start.

## Building with Qt Creator

See [Adding Kits](http://doc.qt.io/qtcreator/creator-targets.html) for documentation on how to setup Qt kits (this works for both MinGW and MSVC). Once you have set up a kit simply open `Iaito.pro`, select a kit and compile.

## Building with Visual Studio

To build with Visual Studio run the following commands from the Iaito root:

```
set PATH=%PATH%;c:\Qt\qt-5.3.2-msvc2013-x86\5.3\msvc2013\bin
mkdir build-msvc2013
cd build-msvc2013
qmake -spec win32-msvc2013 -tp vc ../src
```

You can now open `Iaito.vcxproj` in whatever Visual Studio 2013.
