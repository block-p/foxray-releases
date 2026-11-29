# Foxray releases

This is the single download location for Foxray releases across Android, Linux, Windows, macOS, and iOS. Stable releases contain the Android APK, every desktop build, the unsigned iOS IPA, checksums, and a release manifest.

The stable tag follows Android's version so the Android in-app updater can use GitHub's latest-release endpoint. Desktop artifact names carry their own desktop version. Older Foxhole Android and desktop clients retain compatibility through legacy-named APK downloads and desktop build releases.

- Android requires Android 8.0 or newer. Each APK is signed by the Android project.
- Windows x64 is an executable. Linux packages target Debian-family systems.
- macOS builds are ad-hoc signed and run in proxy mode.
- iOS artifacts are unsigned builds and are provided only when the upstream iOS workflow succeeds.

GitHub Actions in the platform source repositories build and sign releases. The `combined-release.yml` workflow assembles these outputs into one stable cross-platform release; the scheduled sync retains desktop update feeds for older app versions.
