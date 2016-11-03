# Why xorgxrdp

**xorgxrdp** is a collection of modules to be used with the pre-existing Xorg install to make the X server act like X11rdp. Unlike X11rdp, you don't have to recompile the whole X Window System. Instead, additional drivers are installed to a location where the existing Xorg installation would pick them.

# Driver compilation 

The Xorg driver is a git submodule in the xrdp repository. The check it out, run following commands in the checked out xrdp repository.

```
git submodule init
git submodule update
```

The compilation is similar to that of xdrp itself.

```
 cd xorgxrdp
 ./bootstrap
 ./configure
 make
 sudo make install
```

The last command will typically install following files

```
/etc/X11/xrdp/xorg.conf
/usr/lib/xorg/modules/drivers/xrdpdev_drv.so
/usr/lib/xorg/modules/input/xrdpkeyb_drv.so
/usr/lib/xorg/modules/input/xrdpmouse_drv.so
/usr/lib/xorg/modules/libxorgxrdp.so
```

The `configure` script will look for the actual Xorg location, so `lib` could become `lib64` on 64-bit systems.

# Usage

Use the "Xorg" (previously "Session manager") entry in the xrdp chooser when connected. The difference between "X11rdp" and "Xorg" entries in `xrdp.ini` in the value of the `code` key, which is 10 to X11rdp and 20 for Xorg.