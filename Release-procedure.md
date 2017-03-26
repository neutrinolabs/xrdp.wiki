This page should help us when doing a new release.

1. Bump version number in `configure.ac`, `NEWS.md` and `README.md` in devel branch
2. If its a major release (0.8, 0.9, ...) checkout devel branch into a new major version branch (for example, v0.9), if its just a minor version release (for example, 0.9.2), merge devel branch into the the major version branch which is already exists.
3. Merge version branch into master.
4. Create an annotated gpg-signed tag (`git tag -a --sign`) pointing to the version branch head
5. Create tarballs and gpg-sign them.
6. Create a GitHub release draft choosing the annotated tag already created, upload the signed tarballs there.
7. Make the release draft final