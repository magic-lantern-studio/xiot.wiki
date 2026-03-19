Welcome to the xiot wiki!

This repository is used to build the following X3D support libraries:

 * libxiot.a
 * libopenFI.a

where **libxiot.a** is an open source, generic C++ toolkit to import and export X3D in its different XML encoding, ASCII and binary. **libopenFI.a** is an open source implementation of the Fast Infoset (see https://en.wikipedia.org/wiki/Fast_Infoset for more information).

# Wizzer Works Offering

This project was created to provide a working version of _xiot_ that is compatible with the Wizzer Works Magic Lantern project. It is also being used for the Coin X3D implementation, see [coin 4.0.0 hosted on Github](https://github.com/coin3d/coin).

This version of _xiot_ should work independently of Magic Lantern and may be used for projects that are not related to the Wizzer Works technology. The **master** branch is the original source obtained from the [Github web site](https://github.com/Supporting/xiot). The **magiclantern** branch contains the modifications made to support Magic Lantern.

>[!Note]
> The **master** branch is no longer buildable on current CMake versions. Use the **magiclantern** branch to obtain buildable contributions.

# License Terms

This library is free software; you can redistribute it and/or modify it under the terms of the GNU Lesser General Public License as published by the Free Software Foundation; either version 2.1 of the License, or (at your option) any later version.

This library is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU Lesser General Public License for more details.

You should have received a copy of the GNU Lesser General Public License along with this library; if not, write to the Free Software Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA 02111-1307 USA

See the **COPYING** file for details.