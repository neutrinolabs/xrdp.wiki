[![Build Status](https://travis-ci.org/neutrinolabs/xrdp.svg?branch=devel)](https://travis-ci.org/neutrinolabs/xrdp) [![Gitter](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/neutrinolabs/xrdp) ![Apache-License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)

*Current Version:* 0.9.0

# xrdp - an open-source RDP server

## Overview

xrdp provides a graphical login to remote machines using RDP (Microsoft Remote Desktop Protocol). xrdp accepts connections from veriaty of RDP clients: FreeRDP, rdesktop, NeutrinoRDP and Microsoft Remote Desktop Client (for Windows, macOS, iOS and Android).

As Windows-to-Windows Remote Desktop can, xrdp supports not only graphics remoting but also

* two-way clipboard transfer (text, bitmap, file)
* audio redirection
* drive redirection (mount local client drives on remote machine)

RDP transport is encrypted using TLS by default.

![demo](https://github.com/neutrinolabs/xrdp/raw/gh-pages/xrdp_demo.gif)

## Quick Start
### Ubuntu / Debian
```bash
apt-get install xrdp
```

### CentOS
```bash
yum install xrdp
```

### Fedora
```bash
dnf install xrdp
```
* [Building from sources](https://github.com/neutrinolabs/xrdp/wiki#building-from-sources)

## Credits

This project is very much dependent on `NeutrinoRDP`, `FreeRDP`, `rdesktop` and
the work of Matt Chapman and the `NeutrinoRDP` team members, of which I'm a
member.

Mark from up 19.9 was the first to work with RDP server code.

## Environment

Tested with Linux on i386, x64, SPARC and PowerPC.
I've got it compiling and working in windows with Borland free tools.
None of the sesman or Xserver stuff works in windows of course.

## Directory Structure

```
xrdp
├── common
├── docs
├── fontdump
├── genkeymap
├── instfiles
├── keygen ------ xrdp RSA keys generator
├── libxrdp ----- a static library implements the core RDP protocol
├── m4
├── mc
├── neutrinordp -- an rdp client module for proxying RDP connections using NeutrinoRDP.
├── rdp ---------- an rdp client module for connecting to another rdp server
├── sesman ------- a session manager for xrdp that uses Xvnc for the Xserver
├── tcutils
├── tests
├── vnc  --------- a simple vnc client module for xrdp
├── vrplayer ----- a QT player redirects encoded video/audio to clients over xrdpvr channel
├── xorg --------- X11rdp, an Xorg backend for xrdp
├── xorgxrdp ----- Xorg drivers for xrdp
├── xrdp --------- main server code
├── xrdpapi
├── xrdpvr
└── xup ---------- a module used to connect to an rdp specific X11 server
```

Jay Sorg