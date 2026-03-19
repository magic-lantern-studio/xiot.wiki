This page describes how to build _xiot_ for the Windows 11 platform. These instructions use the CMake build environment.

## Table of Contents

* [Dependencies](#dependencies)
  * [MSYS2 Build Dependencies](#msys2-build-dependencies)
    * [Install MSYS2 Toolchain](#install-msys2-toolchain)
    * [Install Dependent Tools and Libraries](#install-dependent-tools-and-libraries)
* [Download the Source](#download-the-source)
* [Create Build Environment](#create-build-environment)
  * [Visual Studio Environment](#visual-studio-environment)
  * [MSYS2 Environment](#msys2-environment)

# Dependencies

## MSYS2 Build Dependencies

### Install MSYS2 Toolchain

Retrieve the msys2-x86_64-20251213.exe installer from the [MSYS2 Installer](https://www.msys2.org/docs/installer/) web site.

Using this executable, install the toolchain in C:\msys64.

### Install Dependent Tools and Libraries

Use the MSYS2 _pacman_ tool to install the dependent tools and libraries. Use the "pacman -S <package>" command inside the MSYS2 terminal to install what you need for development.

The following packages should be installed:

`````
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain
pacman -S mingw-w64-ucrt-x86_64-cmake
pacman -S mingw-w64-ucrt-x86_64-doxygen
pacman -S mingw-w64-ucrt-x86_64-zlib
pacman -S mingw-w64-ucrt-x86_64-xerces-c
`````

# Download the Source

Retrieve the source code from Github _xiot_ repository.

`````
git clone --branch magiclantern https://github.com/magic-lantern-studio/xiot.git
`````

# Create Build Environment

First generate the build environment using _cmake_.

## Visual Studio Environment

Use _cmake_ to generate a build environment with Visual Studio solutions and projects.

The following should be run in a Microsoft cmd.exe terminal:

`````
$ cmake -Hxiot -Bxiot_build -G "Visual Studio 17 2022" -A x64 -DCMAKE_BUILD_TYPE=Release
`````
This will create a _xiot_build_ directory containing the build Visual Studio hierarchy. A Visual Studio Solution, xiot.sln, will be created as well as the .vxproj project files.

>[!Note]
> To make a Debug version of the build, use -DCMAKE_BUILD_TYPE=Debug

## MSYS2 Environment

Use _cmake_ to generate a build environment with MYSYS2 Makefiles.

The following should be run in a MSYS2 terminal:

`````
$ cmake -Hxiot -Bxiot_build -G "MSYS Makefiles" -DCMAKE_BUILD_TYPE=Release
`````

This will create a _xiot_build_ directory containing the build Makefile hierarchy.

>[!Note]
> To make a Debug version of the build, use -DCMAKE_BUILD_TYPE=Debug