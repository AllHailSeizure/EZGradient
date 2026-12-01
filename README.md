# EZGradient

Pixelorama plugin that creates a gradient between two selected pixels.

This is an initial split from EasyTools. Pixelorama 1.2.4 compatibility and interactive behavior still need verification.

## Releasing

In GitHub, open **Actions → Release → Run workflow**, select `master`, and enter a version tag such as `v0.1`. The workflow checks CI for that commit, builds both packages, creates the tag, and publishes the release.

The release includes `EZGradient.zip`, `EZGradient.pck`, and `SHA256SUMS.txt` with checksums for both formats. Use the PCK and its checksum for the Pixelorama Extension Explorer catalog.
