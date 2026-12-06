# BlockWorld — releases

This public repo is the update feed for the BlockWorld Android app. It holds only:

- `version.json` — the update manifest the app checks on launch
  (`versionCode`, `versionName`, `changelog`, `apkUrl`).
- `BlockWorld.apk` — the current signed release build.

The app fetches `version.json` from this repo's raw URL. If the manifest's
`versionCode` is higher than the installed build, the app shows an update
banner with that version's changelog; tapping Update downloads the APK and
Android's installer takes over (same signing key, installs over the old
build, saved worlds are kept). If the device has no internet, the check
does not run at all; if the app is already current, it says nothing.

Source code lives in the private `blockworld` repo. See RELEASE-PROCESS.md
there for how a new update is published.
