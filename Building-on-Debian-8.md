These are steps for building xrdp on debian 8 (jessie) system

* Install xrdp's dependencies
```
sudo apt-get install git autoconf libtool pkg-config gcc g++ make
sudo apt-get install libssl-dev libpam0g-dev libjpeg-dev libx11-dev libxfixes-dev libxrandr-dev
sudo apt-get install flex bison libxml2-dev intltool xsltproc xutils-dev python-libxml2 g++ xutils
sudo apt-get install libfuse-dev libmp3lame-dev nasm libpixman-1-dev xserver-xorg-dev
```

* Clone xrdp and xorgxrdp repository from GitHub
```
BD=´pwd´
mkdir -p "${DB}"/git/neutrinolabs
cd git/neutrinolabs
git clone git://github.com/neutrinolabs/xrdp.git
git clone git://github.com/neutrinolabs/xorgxrdp.git
```

* Build and install xrdp server (Adapt the configure line to activate your needed features)
```
cd "${DB}"/xrdp
git submodule init; git submodule update
./bootstrap
./configure --enable-fuse --disable-rfxcodec --enable-mp3lame --enable-pixman --disable-painter --disable-ipv6
make
sudo make install
```

* Build and install xorgxrdp
```
cd "${DB}"/xorgxrdp
./bootstrap
./configure
make
sudo make install
```
