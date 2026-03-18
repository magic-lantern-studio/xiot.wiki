This page describes how to build xiot for the Ubuntu 24.04 LTS 64-bit Linux platform. These instructions use the CMake build environment.

# Dependencies

TBD

# Download the Source

# Create Build Environment

Use cmake to generate a build environment with Unix Makefiles.

The following should be run in a MSYS2 terminal:

`````
$ cmake -Hxiot -Bxiot_build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
`````

This will create a xiot_build directory containing the build Makefile hierarchy.

>[!Note]
> To make a Debug version of the build, use -DCMAKE_BUILD_TYPE=Debug