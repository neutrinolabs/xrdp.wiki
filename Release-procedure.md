This page should help us when doing a new release.

1. Checkout a new version branch (v0.9.2) based on devel branch.
2. Merge version branch into master.
3. Create an annotated tag (git tag -a) pointing to the version branch head
3. Create tarballs and gpg-sign them.
4. Create a GitHub release draft choosing the annotated tag already created, upload the signed tarballs there.
5. Make the release draft final