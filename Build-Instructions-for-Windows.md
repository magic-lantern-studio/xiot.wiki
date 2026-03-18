This page describes how to build xiot for the Windows 11 platform. These instructions use the CMake build environment.

# MSYS2 Environment

Use cmake to generate a build environment with MYSYS2 Makefiles.

The following should be run in a MSYS2 terminal:

`````
$ cmake -Hxiot -Bxiot_build -G "MSYS Makefiles" -DCMAKE_BUILD_TYPE=Release
`````

This will create a _xiot_build_ directory containing the build Makefile hierarchy.

>[!Note]
> To make a Debug version of the build, use -DCMAKE_BUILD_TYPE=Debug