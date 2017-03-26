This page should help us when doing a new release.

1. Make releases of all submodules.
1. Bump version number in `configure.ac`, `NEWS.md`, `README.md`, `readme.txt`, and `xorg/X11R7.6/rdp/rdp.h` in devel branch. Make sure the old version is not left in any other file.
1. Update `NEWS.md` with the latest changes.
1. Review and update `README.md` as needed.
1. If its a major release (0.8, 0.9, ...) checkout devel branch into a new major version branch (for example, v0.9), if its just a minor version release (for example, 0.9.2), merge devel branch into the the major version branch which is already exists.
1. Merge version branch into master.
1. Create an annotated gpg-signed tag (`git tag -a --sign`) pointing to the version branch head
1. Create tarballs and gpg-sign them. (`make distcheck`, then `gpg -u <IDENTITY> --armor --sign xrdp-0.9.1.tar.gz`)
1. Create a GitHub release draft choosing the annotated tag already created, upload tarballs and their signature there (`xrdp-0.9.1.tar.gz`, `xrdp-0.9.1.tar.gz.asc`).
1. Make the release draft final