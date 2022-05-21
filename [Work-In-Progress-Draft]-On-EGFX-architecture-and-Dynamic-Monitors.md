# Introduction




# Background and history

In the mid-late aughts, from the research I can find, it seems that there was a debate about how to develop good video compression technologies. The first popular experiment was known as M-JPEG, or essentially the JPEG 2000 codec, optimized for video. XRDP itself has a JPEG compression mode that was much faster than the original protocol's raster protocol ancestor. However, it never caught on fully.

The main revelation is that JPEG, while highly compressed, is still a full frame every time. What if, instead, we could leverage high quality compression tech AND not send unnecessary redundant data? Experiments show that the main limiting factor of remote desktop speed is bandwidth. You can do reasonably well with high latency if you have good bandwidth, so reducing the bandwidth is critical.







# References
https://github.com/neutrinolabs/xrdp/wiki/xrdp-unchained
https://github.com/neutrinolabs/xrdp/wiki/xrdp-hardware-encoder-project
https://github.com/neutrinolabs/xrdp/issues/1422