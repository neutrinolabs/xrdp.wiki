# Building xrdp on OSX

Building on OSX is for expert users. You'll need at least openssl from macports or brew: since OSX 10.10, there is no more headers for openssl, but the libs (0.9.8) are still available. By default, linking xrdp against these old libraries will fail.

## Prerequisite
### Install openssl with brew if not installed
`brew install openssl`


### Set the pkgconfig files available in public location:
`ln -s /usr/local/opt/openssl/lib/pkgconfig/openssl.pc /usr/local/opt/openssl/lib/pkgconfig/libssl.pc /usr/local/opt/openssl/lib/pkgconfig/libcrypto.pc /usr/local/lib/pkgconfig/`

### Build xrdp
...
`./configure --prefix=/usr/local/`


...