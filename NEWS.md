# Release notes for xrdp v??.??.?? (2024/??/??)

This version of xrdp is based on the start of the v0.10 branch, documented here:-

https://github.com/neutrinolabs/xrdp/wiki/NEWS-v0.10#branch-v010

# General announcements
None

## Security fixes
None

## New features
* If the client announces support for the RemoteFX codec it is logged (#2946)

## Bug fixes
* Fix some monitor hotplug issues (#2942)

## Internal changes
None

## Known issues
* On-the-fly resolution change with the Microsoft Store version of Remote Desktop client sometimes crashes on connect (#1869)
* xrdp's login dialog is not relocated at the center of the new resolution after on-the-fly resolution change happens (#1867)

## Changes for packagers or developers
* If moving from v0.9.x, read the '[Significant changes for packagers or developers section](https://github.com/neutrinolabs/xrdp/wiki/NEWS-v0.10#significant-changes-for-packagers-or-developers)' for the v0.10 branch.