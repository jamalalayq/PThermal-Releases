# PThermal Releases

Official public release host for **PThermal**, a macOS desktop thermal printer simulator (`hardwareVerified: false`).

- **Download page & install guide:** https://jamalalayq.github.io/PThermal/
- **Latest release:** https://github.com/jamalalayq/PThermal-Releases/releases/latest
- **Latest manifest:** https://github.com/jamalalayq/PThermal-Releases/releases/latest/download/release-manifest.json
- **Latest checksums:** https://github.com/jamalalayq/PThermal-Releases/releases/latest/download/SHA256SUMS.txt

## System requirements

- **macOS 15.0 or later**
- **Apple silicon (M-series / `arm64`) only** — Intel Macs are not supported, and no Intel or Universal builds are distributed.

## Release contents

This repository hosts GitHub Releases downloads, checksums, release metadata, and release notes only. Each release publishes exactly three assets:

1. `PThermal-<version>-arm64.dmg` (for example, `PThermal-1.0.0-arm64.dmg`)
2. `SHA256SUMS.txt`
3. `release-manifest.json`

Release notes are included directly in each GitHub Release description.

## Verify before opening

Download the DMG and `SHA256SUMS.txt` from the official release page in `jamalalayq/PThermal-Releases`, then verify the SHA-256 checksum in Terminal:

```sh
shasum -a 256 PThermal-<version>-arm64.dmg
```

Confirm the output matches the exact digest listed in `SHA256SUMS.txt`.

## Signing status & first launch (Apple Support 102445)

PThermal releases are currently **ad-hoc Hardened Runtime** builds (not Developer ID signed and not Apple notarized).

- Only if you downloaded the DMG from an official `jamalalayq/PThermal-Releases` release, the SHA-256 checksum matches `SHA256SUMS.txt`, and macOS displays an unverified-developer notice, you may open the app via **System Settings → Privacy & Security → Security → Open Anyway** as described in [Apple Support 102445](https://support.apple.com/en-us/102445).
- If the SHA-256 checksum does **not** match, or if macOS reports that the app **"is damaged"** or shows a **malware** warning, **stop and move the download to Trash**. Do not click **Open Anyway**.

## Additional notes

- **Scope & affiliation:** Brand and model names shown inside PThermal identify simulated printer profiles only and imply no endorsement or affiliation (`hardwareVerified: false`).
- **Homebrew:** No official Homebrew Cask is currently published; direct DMG downloads from this repository are the primary distribution channel.
