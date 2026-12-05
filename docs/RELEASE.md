# Release checklist

1. Run `bash test.sh` and `bash build.sh` using the complete source package. The handoff also contains the exact aligned, unsigned 1.0.0 APK from the previous build.
2. Sign the production APK locally with the owner’s MatH-Yu release key. Do not publish the test-signed APK. This project’s first public release needs its own durable private key; if it has already shipped, reuse the matching signer.
3. Verify the signed APK using [Android's apksigner](https://developer.android.com/tools/apksigner). Calculate a new SHA-256 for that exact signed file.
4. Install the signed file on a real phone. Check calculator chaining, the templates, a unit circle, converters in airplane mode, currency refresh, and physical sensors. Do not claim a check passed if it wasn't tested.
5. Make a **draft** GitHub release for `v1.0.0`. Attach only the signed production APK and its checksum. Follow [GitHub’s release documentation](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository).
6. Once the owner approves publication and the release is live, add its verified link to the README. Until then, omit any Download badge.

Never add the private keystore, passwords, build outputs, or unsigned binaries to the Git history. No public repository license has been assumed; choose a license explicitly before describing the project as open source.
