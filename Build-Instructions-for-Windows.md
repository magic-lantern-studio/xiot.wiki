This page describes how to build _xiot_ for the Windows 11 platform. These instructions use the CMake build environment.

## Table of Contents

* [Download the Source](#download-the-source)
* [Create Build Environment](#build-the-environment)
  * [Visual Studio Environment](#visual-studio-environment)
  * [MSYS2 Build Environment](#msys2-build-environment)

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