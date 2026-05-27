# Root Manager for Sonim XP5S

Root management app for the Sonim XP5S, built entirely on-device in Termux. Uses CVE-2019-2215 to gain root access on the device's 3.18 kernel.

## Features

- **Root toggle** — Tap the status card to install or uninstall root
- **Boot persistence** — Automatically re-installs root on device boot (configurable in Settings)
- **App blacklist** — Filter by User/System/All, search and select apps to deny root access via `su`
- **APK/XAPK installer** — Install regular APKs and split APKs (XAPK) using root. Also registers as a handler for APK/XAPK files from file managers.
- **Self-update** — Checks GitHub Releases for newer versions and installs silently via root
- **Dark mode** — System-following theme with manual override (System Default / Light / Dark)
- **D-pad friendly** — Full keyboard/d-pad navigation with visible focus states

## How it works

The app bundles a prebuilt exploit binary (`su`) targeting CVE-2019-2215 (Binder UAF), tuned for the Sonim XP5S's 3.18 kernel. On install:

1. The exploit gains kernel R/W and escalates to root
2. Mounts a tmpfs at `/sbin` and copies `su` + `nsenter` there
3. `/sbin/su` is now available system-wide for root access

The `su` binary enforces a whitelist/blacklist system: apps in `blacklist.txt` are denied root, and Termux is always allowed by default. The blacklist is managed directly from the main screen.

## Build

Requires Termux with `aapt2`, `ecj`, `dx`, `apksigner`, `zip`, and `~/.android/{android.jar,framework-res.apk,debug.keystore}`.

```sh
./build.sh
```

Output: `RootManager.apk`

## Warning

**Do not use root access to modify files in `/system` or other protected partitions.** Doing so will brick your device permanently. If you don't know what that means, don't use the app for anything other than app installation. Use at your own risk — the author assumes no responsibility for bricked devices.

## License

See [LICENSE](LICENSE).
