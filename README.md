[![Build Status](https://travis-ci.org/neutrinolabs/xrdp.svg?branch=devel)](https://travis-ci.org/neutrinolabs/xrdp) [![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/neutrinolabs/xrdp) ![Apache-License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)

*Current Version:* 0.9.0

xrdp - an open-source RDP server
---
xrdp is interoperable RDP server implementation, working with veriaty of RDP clients: Microsoft Remote Desktop Clients (for Windows, macOS, iOS and Android), rdesktop, FreeRDP and NeutrinoRDP.
![demo](http://g.recordit.co/BJmBQj2rUL.gif | height=300px)

Credits
---
This project is very much dependent on `NeutrinoRDP`, `FreeRDP`, `rdesktop` and
the work of Matt Chapman and the `NeutrinoRDP` team members, of which I'm a
member.

Mark from up 19.9 was the first to work with RDP server code.

Environment
---
Tested with Linux on i386, x64, SPARC and PowerPC.
I've got it compiling and working in windows with Borland free tools.
None of the sesman or Xserver stuff works in windows of course.

Directory Structure
---
xrdp directory is the main server code
vnc directory is a simple vnc client module for xrdp
sesman directory is a session manager for xrdp that uses Xvnc for the Xserver
libxrdp directory is a static library needed by xrdp
rdp is an rdp client module for connecting to another rdp server
xup is a module used to connect to an rdp specific X11 server
Xserver is the files needed to build an rdp specific X11 server
COPYING is the license file
design.txt is an attempt to explain the project design
coding_style.md describes the coding style for the project


Quick Start
---
```bash
./bootstrap
./configure
make
sudo make install
```

Jay Sorg