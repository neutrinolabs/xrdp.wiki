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
