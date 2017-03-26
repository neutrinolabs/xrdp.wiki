This page should help us when doing a new release.

1. Bump version number in `configure.ac`, `NEWS.md`, `README.md`, `readme.txt`, and `xorg/X11R7.6/rdp/rdp.h` in devel branch. Make sure the old version is not left in any other file.
2. If its a major release (0.8, 0.9, ...) checkout devel branch into a new major version branch (for example, v0.9), if its just a minor version release (for example, 0.9.2), merge devel branch into the the major version branch which is already exists.
3. Merge version branch into master.
4. Create an annotated gpg-signed tag (`git tag -a --sign`) pointing to the version branch head
5. Create tarballs and gpg-sign them. (`make distcheck`, then `gpg -u <IDENTITY> --armor --sign xrdp-0.9.1.tar.gz`)
6. Create a GitHub release draft choosing the annotated tag already created, upload tarballs and their signature there (`xrdp-0.9.1.tar.gz`, `xrdp-0.9.1.tar.gz.asc`).
7. Make the release draft final