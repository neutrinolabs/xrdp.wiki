

# Bug fixes
- Now sesman sets mandatory LOGNAME environment variable #725
- Exit with failure status if port already in use #644
- Eliminate some hard-coded paths
- Fix some keyboard layout integration (UK, Spanish)
- Fix IPv6 #714

# Other changes


# Known Issues
- Windows 10 Creators Update mstsc.exe shows black screen in RFX mode
- VNC backend cause disconnection
- 32bit color + xorgxrdp + no RFX with mstsc.exe may cause protocol error