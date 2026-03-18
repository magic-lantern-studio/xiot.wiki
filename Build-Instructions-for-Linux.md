This page describes how to build xiot for the Ubuntu 24.04 LTS 64-bit Linux platform. These instructions use the CMake build environment.

# Dependencies

 * libxerces-c-dev - Default XML parser

`````
sudo apt install libxerces-c-dev
`````

# Download the Source

Retrieve the source code from Github xiot repository.

`````
$ git clone https://github.com/magic-lantern-studio/xiot.git
`````

# Create Build Environment

Use cmake to generate a build environment with Unix Makefiles.

The following should be run in a MSYS2 terminal:

`````
$ cmake -Hxiot -Bxiot_build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
`````

This will create a _xiot_build_ directory containing the build Makefile hierarchy.

>[!Note]
> To make a Debug version of the build, use -DCMAKE_BUILD_TYPE=Debug

# Build the Software

To build the source code, do:

`````
$ cd xiot_build
$ make
`````