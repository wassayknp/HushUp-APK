# Hush Up · APK Releases

Public download and update feed for **Hush Up** (`com.wassayknp.hushup`).

This repository hosts only release files and notes. It contains no app source code and no secrets.
The Hush Up app reads the latest release from this public repository to check for updates.
The app sends no token, so this repository must stay public.

## Download

Open the [latest release](https://github.com/wassayknp/HushUp-APK/releases/latest) and download
`HushUp-<version>-release.apk`.

| Version | APK | SHA-256 |
| --- | --- | --- |
| 3.5.0 | [HushUp-3.5.0-release.apk](https://github.com/wassayknp/HushUp-APK/releases/download/v3.5.0/HushUp-3.5.0-release.apk) | `f6fe92cbae5f25d380d5673f34a8f36884cd4dc04bb87a5358948969909f6c98` |

## Install

1. Tap the APK link on your Android phone.
2. If Android asks, allow installs from your browser or file manager.
3. Tap **Install**. Updates install over the old Hush Up app and keep your data, because every
   release is signed with the same release key.

Check the file hash before install (optional):

```bash
sha256sum HushUp-3.5.0-release.apk
```

## In-app updates

Hush Up checks `https://api.github.com/repos/wassayknp/HushUp-APK/releases/latest` at most once a
day, and from **Settings → App updates → Check now**.

- The app shows the new version and the release notes.
- **Update now** downloads the APK in the background.
- The app checks the SHA-256 hash, package name and version code before install.
- Android then shows its own install popup. The user taps **Install**.

The expected SHA-256 comes from GitHub's asset digest, or from a `<apk-name>.sha256` asset next to
the APK. Keep the APK asset name ending in `.apk`.

## Release notes

Each release body lists the changes. A copy of the notes is also attached as
`release-notes-<version>.md`.

## Privacy

Hush Up has no accounts and no analytics. This repository only serves public release files.
