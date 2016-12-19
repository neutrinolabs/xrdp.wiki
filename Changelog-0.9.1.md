# ChangeLog for version 0.9.1 (2016/12/XX)
## New features

  * support for more keyboard layouts
  * support for ipv6 (disabled by default)
  * initial support for remoteFX codec (disabled by default)
  * support for multiple security layers (default: negotiate)
  * support for disabling some Ciphers
  * support for bi-directional Fastpath (enabled by default)
  * support for some client not using drawing (ex: Android RDP client from Microsoft)
  * configurable login screen
  * new Xorg module for integrated support ([xorgxrdp](https://github.com/neutrinolabs/xorgxrdp)) (preferred)
  * updated X11rdp
  * support for several new channels:
      * rdpdr: Device Redirection
      * rdpsnd: Audio Output
      * drdynvc: Dynamic Virtual Channel
      * cliprdr: Clipboard
      * rail: RemoteApp
      * xrdpvr: Video redirection (only implemented by neutrinoRDP client)
      * tcutils: ??
  * support for disabling channels globally or by session type
  * logs are stored in ${XDG_DATA_HOME}/xrdp
  * support for resizing desktop (xrandr)
  * allow to specify the path for Xorg/X11rdp/Xvnc
  * support for systemd startup
  * better support for keyboard detection
  * Multi monitor support

## Security fixes
  * User's password could be recovered from the Xvnc password file
  * X11 authentication was not used
