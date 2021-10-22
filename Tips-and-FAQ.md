# General

## What is RDP? 
RDP stands for Remote Desktop Protocol. It's the protocol developed by Microsoft and used in Windows.
The protocol specification is open and can be found at Microsoft's site. The most basic part is named [[MS-RDPBGCR]](https://docs.microsoft.com/en-us/openspecs/windows_protocols/ms-rdpbcgr/5073f4ed-1e93-45e1-b039-6e30c385867c) (RDP Basic Connectivity and Remoting Graphics). Many other extensions can be found by name prefixed **MS-RDP**.


## What is xrdp?
xrdp, usually spelled in lowercase, is an open-source implementation of the RDP server.

# Clipboard

## What types of data does clipboard transfer supported?

Clipboard transfer(sharing) supports the following types of data in both directions (server to client, client to server).

* text
* image
* file

## How can I restrict outbound clipboard?

Set `RestrictOutboundClipboard` to `true` in `sesman.ini` and restart xrdp-sesman.  See also man sesman.ini(5).

## How can I restrict clipboard file transfer but allow other clipboard transfers?

It is possible _since v0.9.15_. Set `EnableFuseMount` to `false` in `sesman.ini` and restart xrdp-sesman. See also man sesman.ini(5).

If `EnableFuseMount` is set to `false`, also drive redirection will be disabled at the same time. These cannot be controlled separately.
