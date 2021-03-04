# Platform Support Tier

This document defines the platform support tier and policy. 

## Tier 1: Popular, Easy come, Well-tested

Tier 1 platforms are most mature to run xrdp on. Bugs are more likely to be fixed than other Tier because it is easy to get machines to debug, test, and develop. Of course, PRs are welcomed.

Processors:
* x86, ARM (Raspberry Pi)

Operating systems:
* GNU/Linux

## Tier 2: Not supported but it may be work

Tier 2 platforms are architectures for non-mainstream hardware platforms, which are considered legacy systems unlikely to see broad future use, or which has quite a different design of operating system. Some features might be broken due to a lack of OS-specific system calls or library support.

Platform-specific bugs are unlikely to be fixed unless you contribute to the xrdp community. 

Processors:
* other than x86 and ARM

Operating systems:
* macOS
* FreeBSD
* other UNIX-like operating systems

## Tier 2.5: It unlikely to work

xrdp is once designed to be work on Windows but it is not tested and maintained for years. It no longer works on Windows. It is almost abandoned, just there's no official statement yet.

Operating systems:
* Windows


## Tier 3: Officially abandoned

Tier 3 platforms are not supported in any form by the project.

No PRs will be accepted anymore. Architecture-specific codes are to be removed to reduce code complexity.