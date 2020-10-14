# Introduction
These are steps for building xrdp 0.9.4 and xorgxrdp 0.2.4, on debian 8 (jessie) systems. 

This process is confirmed to be working on 09.10.2017 on Ubuntu-Gnome 16.4.1.  
And also with versions `XRDP_VER=0.9.14` and `XORG_XRDP_VER=0.2.4` on Ubuntu 16.04.7.  
There are still caveats with ubuntu due to systemd integration.  

xrdp can use one of these backends: 
* `xorgxrdp`: use the existing `Xorg` installation and add a module `xorgxrdp` for providing modules for RDP suppport
* `X11rdp`: a dedicated X server compiled from sources for `xrdp`
* `Xvnc`: a VNC server with X11 support

The preferred backend is `xorgxrdp`.  
This configuration only activates the `Xorg` backend, so when connecting with a RDP client, be sure to use this session type.

You must install at least one of these backends!

# Dependencies

* Install xrdp's dependencies
```bash
sudo apt-get install git autoconf libtool pkg-config gcc g++ make  libssl-dev libpam0g-dev \
             libjpeg-dev libx11-dev libxfixes-dev libxrandr-dev  flex bison libxml2-dev \
             intltool xsltproc xutils-dev python-libxml2 g++ xutils libfuse-dev \
             libmp3lame-dev nasm libpixman-1-dev xserver-xorg-dev
```

Note for Ubuntu 16.04: if your system is using `-hwe-16.04` suffixed packages  
(for example `linux-generic-hwe-16.04` and `xserver-xorg-core-hwe-16.04`),  
then the `-dev` packages also need to be `-hwe-16.04` suffixed  
(i.e. make sure `xserver-xorg-dev` is not installed and `xserver-xorg-dev-hwe-16.04` is installed instead).

# Build & Install xrdp

## Get the sources 

Check https://github.com/neutrinolabs/xrdp/releases/latest to find the latest version
```bash
XRDP_SRC_DIR="${PWD}"/xrdp
wget https://github.com/neutrinolabs/xrdp/releases/download/v0.9.4/xrdp-0.9.4.tar.gz
tar xvzf xrdp-0.9.4.tar.gz
mv xrdp-0.9.4 "${XRDP_SRC_DIR}"  # renaming to make the other steps clearer
```
Alternatively, clone the git repository if you need the devel branch: `git clone git@github.com:neutrinolabs/xrdp.git`.

## Build the sources:

Note: adapt the `configure` line bellow to activate your needed features:

```bash
cd "${XRDP_SRC_DIR}"
./bootstrap
./configure --enable-fuse --enable-mp3lame --enable-pixman
make
```

## Install the xrdp server on your system 

If you have  xrdp installed from a debian/ubuntu package, remove it first with `sudo apt remove xrdp`.
```bash
cd "${XRDP_SRC_DIR}"
sudo make install
sudo ln -s /usr/local/sbin/xrdp{,-sesman} /usr/sbin
```

# Build & Install xorgxrdp

## Get the sources 
Check https://github.com/neutrinolabs/xorgxrdp/releases/latest to find the latest version
```bash
XORG_XRDP_SRC_DIR="${PWD}"/xorgxrdp
wget https://github.com/neutrinolabs/xorgxrdp/releases/download/v0.2.4/xorgxrdp-0.2.4.tar.gz
tar xvzf xorgxrdp-0.2.4.tar.gz
mv xorgxrdp-0.2.4 xorgxrdp  # renaming to make the other steps clearer
```
Alternatively, clone the git repository if you need the devel branch: `git clone git@github.com:neutrinolabs/xorgxrdp.git`.

## Build & Install the sources:

```bash
cd "${XORG_XRDP_SRC_DIR}"
./bootstrap
./configure
make
sudo make install
```

# Configure xrdp
 - Generate certificate `/etc/xrdp/{cert,key}.pem` if you don't want to use the self-signed certificat
 - Edit `/etc/xrdp/xrdp.ini` and `/etc/xrdp/sesman.ini` to match your needs

# Start xrdp
```bash
sudo systemctl enable xrdp
sudo service xrdp start
# optional: set the service to start after a reboot
# sudo systemctl enable xrdp
```

# Compilation of X11rdp
If you don't want to use the xorgxrdp module, you can still build a local Xserver dedicated to xrdp: X11rdp.

```bash
cd "${XRDP_SRC_DIR}"/xorg/X11R7.6"
./buildx.sh /opt/X11rdp
sudo ln -s /opt/X11rdp/bin/X11rdp /usr/bin
```