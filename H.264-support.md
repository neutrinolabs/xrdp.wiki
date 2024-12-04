# About xrdp's H.264/AVC support

Since v0.10.2, xrdp supports software H.264 encoding in graphics remoting. H.264, also known as AVC (Advanced Video Coding), is a widely used video compression standard for high-definition video which is already available in Windows-to-Windows 

## Supported Encoders

Currently, only software encoders are supported. xrdp supports [x264](https://www.videolan.org/developers/x264.html) and [OpenH264](https://github.com/cisco/openh264) as H.264 encoders. 

According to the results of quick testing by developers, x264 provides a smoother experience than OpenH264 in the context of usage within xrdp. Therefore, we recommend using x264 if both encoders are available.

## Prerequisites

### For distro package maintainers

### For system administrators or users

## Known Issues