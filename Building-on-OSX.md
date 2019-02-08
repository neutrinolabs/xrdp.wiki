# Building xrdp on OSX

Work in progress.

Since Mac OS 10.10, the OpenSSL headers are not included with the Xcode command line tools. The libraries are available, but they are obsolete (0.9.8). Linking xrdp against those old libraries will fail. You'll need OpenSSL from MacPorts or Homebrew.

## Prerequisites

* Install Xcode command line tools: ```xcode-select --install```
* Install Homebrew: http://brew.sh/
* Install OpenSSL from Homebrew: `brew install openssl`
* Install Automake + Autoconf: `brew install automake`
* Instal Libtool: `brew install libtool`
* Install pkgconfig: `brew install pkgconfig`
* Install nasm: `brew install nasm` (needed by librfxcodec)
* Install XQuartz: https://www.xquartz.org/

## Build xrdp
Get the release tarball xrdp-0.9.1.tar.gz and unpack it.
```bash
./bootstrap
./configure PKG_CONFIG_PATH=/usr/local/opt/openssl/lib/pkgconfig
make
sudo make install
```

## Build xorgxrdp
Get the release tarball xorgrdp-0.2.0.tar.gz and unpack it.
```bash
./bootstrap
./configure PKG_CONFIG_PATH=/opt/X11/lib/pkgconfig
make
sudo make install
```

## Ok, whats next?

- service is in ... 
```
❯ which xrdp
/usr/local/sbin/xrdp
```
- How do we make this service auto start on macOS High Sierra?
- can run `sudo /usr/local/sbin/xrdp` and connect via client.. but produces black screen why?