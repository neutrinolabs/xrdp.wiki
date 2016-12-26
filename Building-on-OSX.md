# Building xrdp on OSX

Work in progress. You'll need at least openssl from macports or brew: since OSX 10.10, there is no more headers for openssl, but the libs (0.9.8) are still available. By default, linking xrdp against these old libraries will fail.

## Prerequisite
### Install openssl with brew if not installed
`brew install openssl`

### Build xrdp
Get the tarball xrdp-0.9.1.tar.gz, and untar it.
`./configure --prefix=/usr/local PKG_CONFIG_PATH=/usr/local/opt/openssl/lib/pkgconfig`

`sudo make install`

# Build xorgxrdp
## Prerequisite
### Install Xquartz
The headers and binaries will go in `/opt/X11`

### Build xorgxrdp
Get the tarball xorgrdp-0.2.0.tar.gz, and untar it.

`./configure PKG_CONFIG_PATH=/opt/X11/lib/pkgconfig`


`sudo make install`