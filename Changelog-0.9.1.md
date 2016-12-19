# Release notes for XRDP 0.9.1 (2016/12/XX)
## New features

  * New xorgxrdp backend using existing Xorg with additional modules
  * Improvements to X11rdp backend
  * Support for more keyboard layouts
  * Support for IPv6 (disabled by default)
  * Initial support for RemoteFX Codec (disabled by default)
  * Support for multiple security layers (RDP and TLS)
  * Support for disabling SSLv3
  * Support for bi-directional fastpath
  * Support for no-orders clients, such as MS RDP client for Android (disabled by default)
  * More configurable login screen
  * Support for several new channels:
      * rdpdr: Device Redirection
      * rdpsnd: Audio Output
      * drdynvc: Dynamic Virtual Channel
      * cliprdr: Clipboard
      * rail: RemoteApp
      * xrdpvr: Video redirection (only implemented by neutrinoRDP client)
      * tcutils: ??
  * Support for disabling channels globally or by session type
  * Logs are stored in ${XDG_DATA_HOME}/xrdp
  * Allow to specify the path for backends (Xorg, X11rdp, Xvnc)
  * Added files for systemd support
  * Multi monitor support

## Security fixes
  * User's password could be recovered from the Xvnc password file
  * X11 authentication was not used
