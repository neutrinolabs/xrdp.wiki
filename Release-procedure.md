This page should help us when doing a new release.

1. Make releases of all submodules.
1. Update submodules in the devel branch.
1. Bump version number in `configure.ac`, `NEWS.md`, `README.md`, `wiki homepage`, and `xorg/X11R7.6/rdp/rdp.h` in devel branch. Make sure the old version is not left in any other file.
1. Update `NEWS.md` with the latest changes.
1. Review and update `README.md` as needed.
1. If its a major release (0.8, 0.9, ...) checkout devel branch into a new major version branch (for example, v0.9), if its just a minor version release (for example, 0.9.2), merge devel branch into the the major version branch which is already exists.
1. Merge version branch into master.
1. Create an annotated gpg-signed tag (`git tag -a --sign`) pointing to the version branch head
1. Make a clean checkout. Create the tarball (`./bootstrap && ./configure && make distcheck`).
1. gpg-sign the tarball (`gpg -u <IDENTITY> --armor --detach-sig --sign xrdp-*.tar.gz`)
1. Create a GitHub release draft choosing the annotated tag already created, upload tarballs and their signature there (`xrdp-*.tar.gz`, `xrdp-*.tar.gz.asc`).
1. Make the release draft final