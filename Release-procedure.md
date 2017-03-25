This page should help us when doing a new release.

1. Bump version number in `configure.ac`, `NEWS.md` and `README.md` in devel branch
2. Checkout a new version branch (for example, v0.9.2) based on devel branch.
3. Merge version branch into master.
4. Create an annotated tag (git tag -a) pointing to the version branch head
5. Create tarballs and gpg-sign them.
6. Create a GitHub release draft choosing the annotated tag already created, upload the signed tarballs there.
7. Make the release draft final