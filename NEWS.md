# Release notes for xrdp v??.??.?? (2026/??/??)

This version of xrdp is based on the start of the v0.10 branch, documented here:-

https://github.com/neutrinolabs/xrdp/wiki/NEWS-v0.10#branch-v010

# General announcements
- The suffixes of the `km-*` and `xrdp_keyboard` keyboard mapping files in `/etc/xrdp` have changed from `.ini` to `.toml`. The files are now TOML-compatible. They contain updated mappings which should be easier to read and debug. Users with custom `km-*` mapping files will need to use the `xrdp-genkeymap` utility to generate new files. This change was introduced in #3039 (`km-*.toml`) and #3512 (`xrdp_keyboard.toml`)
- Support for utmp/wtmp file is provided in this release. If you use this, be aware that these files are only updated when an xrdp session is created or destroyed. Disconnections and reconnections to the same session are not tracked. In particular:-
  * the FROM address for a client (as shown by the w command) reflects the IP address of the client at the time of creation, and not the address of the currently connected client.
  * Sessions started by the xrdp-sesrun command do not have a FROM address.
- The `use_vsock` parameter in xrdp.ini is deprecated. Use 'port=vsock://' instead.
- The compile-time support for rdesktop's custom microphone extension has been removed (#3857). This was disabled by default.
- A new login UI using LVGL is available in this release (#3876)
- The xrdp process will no longer run as root, due to the attack surface it presents to the network. Either create the unprivileged user:group xrdp:xrdp, or set suitable defaults for `runtime_user` and `runtime_group` in xrdp.ini.

## Security fixes
- Unauthenticated RDP security scan finding / partial auth bypass (no CVE). Thanks to @txtdawg for reporting this.
- If the machine is configured in FIPS mode, classic RDP security will not be negotiated (#3455)
- [CVE-2025-68670: Improper bounds checking of domain string length leads to Stack-based Buffer Overflow](https://nvd.nist.gov/vuln/detail/CVE-2025-68670)
- The checking of messages between xorgxrdp and xup has been generally tightened (no CVE) (#3935, #3961)
- Some cryptographic material is now cleared from the stack when running classic RDP security (#3980)
- [CVE-2026-32105](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-j2jm-c596-c5q3) (see also #3975)
- [CVE-2026-32107](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-p5m6-7m43-pjv9)
- [CVE-2026-32623](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-phw3-qp59-x2v4)
- [CVE-2026-32624](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-7q2g-6fjr-h6pp)
- [CVE-2026-33145](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-rmvv-7633-fg7h)
- [CVE-2026-33516](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-rvh9-9wm3-28c7)
- [CVE-2026-33689](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-92mr-6wpp-27jj)
- [CVE-2026-35512](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-jg6p-7fg8-9hh6)
- [CVE-2026-41252](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-w5vg-6qmv-j63j)
- [CVE-2026-41521](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-v8w6-pf78-9458)
- [CVE-2026-44178](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-hh7r-2rmq-q4g4)
- [CVE-2026-42218](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-3wr5-fwmh-qh34)
- [CVE-2026-44978](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-9cg5-f7m7-ppvj)
- [CVE-2026-54538](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-9j3q-9mvw-qv7j)
- [CVE-2026-55238](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-mg8j-x9rw-9xv3)
- [CVE-2026-55626](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-m3xx-cpc4-982r)
- [CVE-2026-55639](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-6g36-mxcf-r3gc)
- [CVE-2026-55645](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-3m4m-h22g-c7xx)
- [CVE-2026-69161](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-p5ww-6v77-pvqh)
- [CVE-2026-69169](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-hx5m-g763-j33x)
- [CVE-2026-79928](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-72g7-fgfh-fc89)
- [CVE-2026-79936](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-cwg8-fmmx-fqx9)
- [CVE-2026-81169](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-g3pg-fxr8-356p)
- [CVE-2026-81171](https://github.com/neutrinolabs/xrdp/security/advisories/GHSA-m4qv-wr9r-xpjr)

Thanks to @exploitintel, @smittix, @hessandrew and @the-deniss!


## New features
* If the client announces support for the RemoteFX codec it is logged (#2946)
* `utmp` support (if required on your system) can now be compiled in with `--enable-utmp` (#2745). `wtmp` and `lastlog` support are available via PAM on Linux systems.
* Unicode character input via ibus is now supported (#3058 #3090) - thanks to @seflerZ for contributing this feature.
* Media keys in VNC sessions are now supported (#3022) - thanks to @sasha0552 for contributing this feature.
* Keyboard mapping files now map RDP scancodes directly to KeySyms and characters (#3039). Previously X11 base keycodes were used in this file. Removing the dependency on X11 base means we can use evdev keycodes on suitable systems (currently Linux and FreeBSD), and also fixes keyboard mapping problems where the system generating the keymap(s) used a different keycode set than the runtime platform.
* GFX-RFX lossy compression levels are now selectable depending on connection type on the client (#2973)
* The scancode to keycode mapping logic is now entirely located within xrdp, allowing 'evdev' or 'base' X11 keycode mappings to be used as required (#3138)
* (librfxcodec) Add neon acceleration support for progressive encoding (neutrinolabs/rfxcodec#68)
* (librfxcodec) Removed some unnecessary shift operations (neutrinolabs/rfxcodec#69)
* A new config file `gfx.toml` has been introduced to configure detailed parameters for GFX (#3214)
* FUSE operations can now use direct I/O to bypass the block cache (#3255)
* Supported clients can now skip channel join messages (#3261)
* xorgxrdp version mismatches are now displayed to the user immediately rather than a 'blue screen' (#3197)
* Support for Colemak keyboard (#2192 #3319)
* Add Czech keyboard (#3348 #3359)
* Add Hungarian keyboard (#3424 #3429)
* Add Latvian keyboards (#3511 #3518 #3779)
* Add Slovenian keyboard (#3668 #3669)
* Add Turkish Q keyboard (#3865 #3872)
* The statvfs system call is now supported on the FUSE filesystem (#3304)
* A path can now be specified for the chansrv log file (#3345)
* The number of threads assigned to the x264 encoder can now be configured (#3366 #3368)
* The colon in a share name passed from the client can be replaced with another character (#3382)
* Add an option to allow XAUTHORITY to be moved away from $HOME (#3393)
* users in the TerminalServerAdmins group now have additional administrative privileges via xrdp-sesadmin (#3351)
* Improved keyboard fallback logic for xorgxrdp results in better support for some keyboard variants (e.g. Brazil ABNT2) #3476
* A new session type (Xvnc over Unix Domain Socket) has been added. Although intended primarily for Enterprise FIPS installations which use the Xvnc backend, this can be used with TigerVNC on any platform to improve security (#3452)
* A new `StartupWaitTime` parameter has been added. This allows sesman to detect when a session fails to start correctly, and inform the user (#3483)
* The VNC back-end interface now understands RFB versions 3.7 and 3.8, in addition to version 3.3 (#3460)
* When running as a Hyper-V VM, additional security features can be provided by setting the `vmconnect` parameter in xrdp.ini. Thanks to @gpotter2 for this great feature (#3514)
* Connecting to a session managed by sesman now closes other connections to that session (#3543 #3567)
* The connection close status is now correctly reported to the client (#3890)
* VNC module now supports forwarded resize requests (#3592)
* TLS pre-master secrets can now be recorded for packet captures (#3616)
* Add a `FuseRootReportMaxFree` to work around 'no free space' issues with some file managers (#3632)
* Login screen now uses fastpath PDUs where available (#3613)
* Alternate shell names can now be passed to startwm.sh in an environment variable for more system management control (#3624 #3642 #3695)
* xrdpapi: Add a way to monitor connect/disconnect events (#3640 #3694)
* Allow sessions to be distinguished based on XRDP instance_name configuration by using new policy (#3686)
- Add support for 2.2.9.1.1.4.2 Pointer Position Update (#3714)
- A session is now told the codec a client has connected with via the `XRDP_SESSION_CODEC`environent variable (#3903)

## Bug fixes
* Fix some monitor hotplug issues (#2942)
* GFX: Fix disconnect on resize of busy windows (#2962)
* Fall back to IPv4 if IPv6 capable but don't have an IPv6 address set (#2967)
* Don't generate a corefile when generating SIGSEGV during unit testing (#2999)
* If the drdynvc static channel isn't available, disable GFX gracefully (#2990)
* A buffer misconfiguration which affects performance on high bandwidth, high latency links has been addressed (#2910)
* A permissions fix for the socketdir update in #2731 has been issued (#3011)
* A regression in the code for creating the chansrv FUSE directory has been fixed (#3067)
* Fix a systemd dependency ("network-online.target") #3086 
* A problem in session list processing which could result in incorrect display assignments has been fixed (#3103)
* A problem in GFX resizing which could lead to a SEGV in xrdp has been fixed (#3107)
* GFX resizing is now more efficient (#3755)
* Some code quality issues with the libxrdp notify interface which could lead to a SEGV have been addressed (#3719 #3734)
* A problem with the US Dvorak keyboard layout has been resolved (#3081 #3112)
* Fix a regression when the server tries to negotiate GFX when max_bpp is not high enough (#3118 #3121)
* Fix a GFX multi-monitor screen placing issue on minimise/maximize (#3075 #3111)
* Fix an issue some files are not included properly in release tarball (#3149 #3151)
* Using 'I' in the session selection policy now works correctly (#3167 #3170)
* A potential name buffer overflow in the redirector has been fixed [no security implications] (#3172)
* An unnecessary licensing exchange during connection setup has been removed. This was causing problems for FIPS-compliant clients (#3132 #3143)
* Bug #2518 which affects FIPS-compliant Enterprise installations can be addressed by using the new 'Xvnc over UDS' session type (#3452 #3726)
* Redirector improvements. Removed some unnecessary limitations on filename lengths, and improved compatibility with FreeRDP (#3165 #3173). Special thanks to @tsz8899 for raising this and working with the team.
* Various bugs associated with not using evdev keycode mappings are fixed (#355, #621)
* Fix misreported cache size (#3209)
* Clarified Policy setting in sesman.ini (#3234)
* Updated Xorg paths in sesman.ini to include more recent distros (#3663)
* Fixed a regression in support for non-resizeable VNC sessions (#3239)
* A regression in chansrv functionality when used in standalone mode for VNC sessions has been fixed (#3243). This was introduced by the move to the v0.10.x sockets dir layout
* A problem where waitforx was hanging on a network connection with some network configurations has been fixed (#3297 #3336)
* The KDE Dolphin file manager can now save files to a mapped drive (#3300)
* pam_limits.so is now included explicitly for Debian and derivatives (#3343)
* Fix potential memory leaks (#3363 #3378 #3387)
* Documentation fixes (#3402)
* Various Coverity warnings have been addressed (#3394 #3410 #3421 #3505 #3927)
* xrdp now copes with a mis-installed openh264 encoder (#3405 #3413)
* FreeBSD: xrdp now avoids creating sessions with the same display number as forwarded X session over ssh (#3381 #3390)
* sesman can now be restarted without losing information about sessions (#800 #3346)
* A race condition at chansrv startup which can result in chansrv not being killed has been addressed (#3481)
* systemd detection has been improved on Debian-based systems (#3497 #3501 #3503)
* xrdp sessions fail with Quest/OneIdentity Safeguard for Privileged Sessions (#3498 #3509)
* A possible double-free on chansrv exit has been addressed (#3545)
* A situation where the xrdp service could not be stopped with Remmina clients has been addressed (#3525 #3531)
* Situations where copy-paste did not work following a reconnect are addressed (#1188)
* Allow an empty X11 UTF8_STRING to be pasted to the clipboard (#3580 #3581)
* Fix a regression introduced in v0.10.x, where it became impossible to connect to a VNC server which did not support the ExtendedDesktopSize encoding (#3540 #3583)
* Inconsistencies with [MS-RDPBCGR] have been addressed (#3606 #3607)
* A reference to uninitialised data within the verify_user_pam_userpass.c module has been fixed (#3637)
* Prevent some possible crashes when the RFX encoder is resized (#3590 #3600)
* Do not overwrite a VNC port set by the user when not using sesman (#3671)
* Fix regression from 0.9.x when freerdp client uses /workarea (#3618 #3636)
* Fixes a crash where a resize is attempted with drdynvc disabled (#3672 #3677)
* Fix a possible race when creating the same directory path from different threads (#3683)
* Allow username-affixed token to be used with RDP_AUTO_LOGON flag set in client (#3698)
* Prevented error messages on connect related to mixed IPv4/IPv6 code (#3391)
* Allow username-affixed token to be used with INFO_AUTOLOGON flag set in client (#3698)
* A problem which prevented DRDYNVC PDUs fragmented at the DRDYNVC channel level has been found and addressed. Thanks to @the-deniss for this one (#3829)
* Invalidate stale pointer bookkeeping on cache reset (#3878)
* imlib2 version 1.12.7 is now supported (#3880)
* xrdp can now read sesman's ListenPort properly (#3902)
* a monitor layout change at the same bounding box is a resize (#3907)
* Failed connection to VNC sessions because of resize race condition (#3946 #3947)
* A regression on files opened with O_TRUNC in the FUSE filesystem has been fixed (#3969)
* A rounding error with log timestamps has been fixed (#3994)
* No attempt is now made to start an X11 session when one is not available (#3889)

## Internal changes
* Remove tcutils channel from xrdp.ini which was already removed in #1943 (#2970)
* Adjust some log levels that are too verbose (#2954)
* Remove duplicate DEBUG output (#2976)
* GFX memory usage for large screens is greatly improved (cherry-pick of #3013)
* librfxcodec SSE2 performance improvements (#3031)
* Compiler option `-Wmissing-prototypes` is now enabled for gcc and clang (#2829)
* FreeBSD CI bumped to 14.4/15.1 (#3104 #3428 #3684 #3798 #3905)
* CI version updates : cppcheck to v2.20.0 and astyle to 3.4.14 (#3037 #3291 #3312 #3439 #3572 #3700 #3743)
* CI removes snap from Ubuntu runners before installing updates (#3925)
* (librfxcodec) Remove use of __m128i_u (neutrinolabs/rfxcodec#69)
* Add coverity scan (#3059)
* Remove xrdp_sec_in_mcs_data() function (#3263)
* os_calls functions time1() and time2() have been removed (fixing a potential Y2038 issue) and time3() has been replaced with a standards-compliant `g_get_elapsed_ms()`.
* The BSD `strlcpy()` function is now used internally (#3477)
* The `struct xrdp_client_info` is now longer shared with `xorgxrdp`. A new structure `struct xup_client_info` is provided for this purpose (#3534)
* The -Wextra flag is added to the compilation command for gcc / clang (#3660)
* More cppcheck options are now enabled (#3657 #3731 #3732)
* An unnecessary include of sys/signal.h causing a compile warning on MUSL-C has been removed (#3678)
* CI: Add sanitized build with UndefinedBehaviorSanitizer (#3659)
* The unused Kerberos and pam_userpass authentication modules have now been removed (#3768)
* CI: Switch FreeBSD CI from Cirrus CI to GitHub Actions (#3798)
- Refine FreeBSD specific RC script to generate keys and certificate on first startup (#3873 #3988)
- The BSD explicit_bzero() call is now available on all platforms (#3892)
- The unused back-end module libmc.so has been removed (#3921)
- Incorrect alpha data is no longer sent when the planar codec is used (#3869 #3951)
- xup now validates everything received from the display backend (#3935)
- Minor hardening fixes (#3837)
- An interface to allocate non-paged memory has been added (#3923)
- vsock errors are logged as errors rather than debug messages (#3852)
- Incoming chunks on channels are now handled by a common module (#3839 #3845)
- The EGFX test suite has been expanded (#3970)


## Known issues
* On-the-fly resolution change with the Microsoft Store version of Remote Desktop client sometimes crashes on connect (#1869)
* xrdp's login dialog is not relocated at the center of the new resolution after on-the-fly resolution change happens (#1867)
* If using `lastlog` support via `pam_lastlog`, be aware that reconnections do not update the `lastlog` file, as these connections do not result in new sessions being opened.

## Changes for packagers or developers
* If moving from v0.9.x, read the '[Significant changes for packagers or developers section](https://github.com/neutrinolabs/xrdp/wiki/NEWS-v0.10#significant-changes-for-packagers-or-developers)' for the v0.10 branch.
* On Linux, compile with `--enable-utmp` for `utmp` support. If `wtmp` and `lastlog` support are required, check `/etc/pam.d/xrdp-sesman` is configured appropriately when packaging.
* The libxkbfile-dev package (or equivalent) is now required to build xrdp (see #3039)
* The product now contains support for running the xrdp process as an unprivileged user (#2974 #3599 #3602). See also https://github.com/neutrinolabs/xrdp/wiki/Running-the-xrdp-process-as-non-root
* `xrdp.ini` and `sesman.ini` are now dynamically substituted during the build process (it was not working as intended before) (#3187 #3189)
* The libfuse version required is now > 3.1.0 (#3275)
* The config subdirectory (`xrdp` part of `/etc/xrdp`) also can be configured (#3368)
* The names of files in the sockets directory have changed to allow for Wayland support (#3729)
* The unfinished PIV smartcard support is now disabled by default, but can be re-enabled by adding `--enable-smartcard` to the configure command. Because of possible security issues with this code, this should only be done by developers working in non-production environments (#3758)
* The FreeBSD TLS certificate is now generated on first startup, to prevent issues with creating VM images with xrdp (#3873)
* The xrdp daemon can no longer run as root. During package installation, create the non-privileged user and group (e.g. xrdp:xrdp) to run the xrdp daemon under, or make other arrangements to achieve this (#3933)