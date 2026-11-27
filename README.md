# Wokki releases

Wokki is a chat and voice app on Mumble servers: rooms you talk in, chats
beside them, and private messages between Wokkis. This repository holds
the Mac app's releases only (no source). Each release is on the
[Releases](../../releases) page.

The terminal client is [clwokki](https://github.com/dardevelin/clwokki-releases).

## Installing

- **macOS 27 or later**: `Wokki-Mac-VERSION.dmg`; open it and drag Wokki
  to Applications. The app and the disk image are Developer ID signed and
  notarized.
- **Homebrew**: `brew install --cask dardevelin/tap/wokki`, from the tap
  [dardevelin/homebrew-tap](https://github.com/dardevelin/homebrew-tap).

## Updating

`brew upgrade --cask wokki`, or download the newer disk image from the
Releases page.

## Checking a release

`SHA256SUMS` lists each file's SHA-256: `shasum -a 256 -c SHA256SUMS` in a
folder with the files.
