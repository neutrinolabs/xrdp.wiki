Based on testing with xrdp v0.9.1

| Client              | Vendor            | Version              | Platform | Known Issues                                                                                                      |
|:--------------------|:------------------|:---------------------|:---------|:------------------------------------------------------------------------------------------------------------------|
| RD Client           | Microsoft         | 8.1.27.1610241113    | iOS      | Can't connect using TLS security layer, client app crashing                                                       |
| Parallels 2x Legacy | Parallels         | 15.0.3872            | Android  | Connects only with fastpath=none or fastpath=input at 16 bpp, shows garbled image                                 |
| Parallels Client    | Parallels         | 15.5.0.15553         | Android  | Connects only with fastpath=none or fastpath=input at 16 bpp, shows black screen                                  |
| RD Client           | Microsoft         | 8.1.44.223           | Android  | Mouse cursor doesn't move to the tap location                                                                     |
| RD Client Beta      | Microsoft         | 8.1.44.223           | Android  | Mouse cursor doesn't move to the tap location                                                                     |
| aFreeRDP            | FreeRDP           | 1.2.0-beta1+android9 | Android  | White screen if RemoteFX is enabled                                                                               |
| Parallels Client    | Parallels         | 15.5 (build 15675)   | Mac OS   | Either bitmap compression should be disabled on the client, or fastpath should be "none" or "input" on the server |
| Remote Desktop Beta | Microsoft         | 8.2.29               | Mac OS   | Fonts are not shown on the login screen                                                                           |
| Jump Desktop        | PhaseFive Systems | 7.2.1                | Mac OS   | Can't connect to xrdp. (TLS issue, protocol PDU error)                                                            |
