

# Bug fixes
- Now sesman sets mandatory LOGNAME environment variable #725
- Exit with failure status if port already in use #644
- Eliminate some hard-coded paths
- Fix some keyboard layout integration (UK, Spanish)
- Fix handle OS when IPv6 disabled #714
- Fix sesadmin shows error when no sessions #797
- Fix TLS spins 100% CPU #728
- Fix Xvnc backend disconnects when some data copied to clipboard #755
- Pick up the first section if given section(domain) doesn't match anything #750


# Other changes
- Log user-friendly messages when certificate/privkey is inaccessible 
- Optimize startwm.sh for SUSE
- Several cleanups and optimizations

# Known Issues
- Windows 10 Creators Update mstsc.exe shows black screen in RFX mode
- VNC backend may cause disconnection when clipboard enabled #755
- 32 bit color + no RFX mode may cause disconnection because of protocol error #737