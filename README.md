# MyNotes Updates

This public repository is reserved for **Android release files and update metadata only**.
The application source code remains in the private repository:
https://github.com/mhmdsmans1988/MyNotes-Android

## Update manifest

Stable manifest URL:
https://raw.githubusercontent.com/mhmdsmans1988/MyNotes-Updates/main/latest.json

No public installable release has been published yet. The manifest therefore has
`available: false`; update clients must not offer an installation while this is false.

## Release requirements

Before enabling an update:
1. Build a release APK signed with the permanent Android release key.
2. Keep the same application ID (`com.example.mynotes`) and signing key for every update.
3. Increase `versionCode` for every release.
4. Publish the APK as a release asset in this repository.
5. Update `latest.json` with the exact APK URL and its SHA-256 digest.
6. Test upgrading over the previously installed release before public rollout.

Android requires user approval to install an APK downloaded outside Google Play.
