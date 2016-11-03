The rdp driver is a module to be used with the Xorg install from your distribution. You don't have to recompile the whole X11R6 install it with X11rdp on  your system, but instead, install the rdp driver onto the system, next to other drivers.

# Driver compilation 
In the base directory from xrdp:

The Xorg driver is a git submodule, you may need to execute
```shell
git submodule init
git submodule update
```
```shell
 cd xorgxrdp
 ./bootstrap
 ./configure
 make
 sudo make install
```

You'll get new files into the xorg install:
 
  * /usr/lib/xorg/modules/input/xrdpkeyb_drv.so
  * /usr/lib/xorg/modules/input/xrdpmouse_drv.so
  * /usr/lib/xorg/modules/drivers/xrdpdev_drv.so
  * /usr/lib/xorg/modules/libxorgxrdp.so
  * /etc/X11/xrdp/xorg.conf

The `configure` script will look for the actual Xorg location, so `lib` could be `lib64` on 64-bit systems.

# Usage
Use the "Xorg" (previously "Session manager") entry in xrdp chooser at connection. The main difference is the ''code=20'' which make usage of Xorg driver instead of X11rdp