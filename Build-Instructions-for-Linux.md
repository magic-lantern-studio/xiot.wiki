This page describes how to build _xiot_ for the Ubuntu 24.04 LTS 64-bit Linux platform. These instructions use the CMake build environment.

## Table of Contents

* [Dependencies](#dependencies)
  * [XML Parser](#xml-parser)
    * [Xerces C Library Dependency](#xerces-c-library-dependency)
  * [Documentaton](#documentation)
    * [Latex Support](#latex-support)
* [Download the Source](#download-the-source)

# Dependencies

The _xiot_ support library for X3D file parsing requires a third-party XML library and zlib compression library to build.

## XML Parser

_xiot_ requires XercesC or the Expat XML parser. You can choose your favorite XML parser using the **XML_PARSER_SELECTION** option for CMake.

Information on the Apache XML parser, Xerces, can be found at https://xerces.apache.org/xerces-c/.

### Xerces C Library Dependency

The default XML parser is Xerces. You will need to install the development library, _libxerces-c-dev_ if you choose this default XML parser.

`````
sudo apt install libxerces-c-dev
`````

## Documentation

### Latex Support

To support latex documentation, you will need to install the folling:

`````
sudo apt install texlive-latex-recommended
`````

# Download the Source

Retrieve the source code from Github _xiot_ repository.

`````
git clone --branch magiclantern https://github.com/magic-lantern-studio/xiot.git
`````

# Create Build Environment

Use cmake to generate a build environment with Unix Makefiles.

The following should be run in a MSYS2 terminal:

`````
cmake -Hxiot -Bxiot_build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
`````

This will create a _xiot_build_ directory containing the build Makefile hierarchy.

>[!Note]
> To make a Debug version of the build, use -DCMAKE_BUILD_TYPE=Debug

# Build the Software

To build the source code, do:

`````
cd xiot_build
make
`````
This will build the following artifacts:

`````
$ tree bin
[Mar 18 11:38]  bin
├── [Mar 18 11:38]  createEventLog
├── [Mar 18 11:37]  ioTest
├── [Mar 18 11:37]  libopenFI.a
├── [Mar 18 11:37]  libxiot.a
├── [Mar 18 11:37]  parserPerformance
├── [Mar 18 11:37]  shapeCounter
├── [Mar 18 11:37]  simpleTest
├── [Mar 18 11:37]  sourceGenerator
└── [Mar 18 11:37]  x3db2x3d
`````

# Install Libraries

To install the library, header files and documentation, do the following:

`````
make install
`````

# Generate API Documentation

To generate the HTML documentation for _xiot_, you need to add the ****BUILD_XIOT_DOCS**** macro when running CMake. For example:

`````
cmake -Hxiot -Bxiot_build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DBUILD_XIOT_DOCS=ON
`````
Then use the doc target to generate API documentation:

`````
cd xiot_build
make doc
`````

The generated documentation will be located in the new _doc/html_ directory.