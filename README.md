# Yume

An anime launcher for Windows 11. It keeps track of what you watch, and plays episodes in
its own window.

**[Download the latest version](https://github.com/Yume-Studio-Official/yume-updates/releases/latest)**

It needs Windows 11 (64-bit) and no administrator rights. Once it's installed, Yume finds
new versions by itself. You decide when to restart.

Yume isn't signed with a paid certificate, so Windows may warn about an unknown publisher.
The checksums of all files are in [SHA256SUMS.txt](SHA256SUMS.txt).

## Good to know

- Yume doesn't host any videos. It looks them up on websites that have nothing to do with
  Yume. Whether you may watch something there depends on the law where you live. Please
  support the official releases of what you enjoy.
- You need a free Yume account. It keeps your library the same on all of your devices. Others
  only see what you choose to show, and you can delete everything at any time. There are no
  ads and no tracking.
- Yume isn't connected to the catalog its details come from, MyAnimeList, mpv or any studio or streaming service.

## What's in this repository

| File | What it's for |
|---|---|
| `update.json` | Tells Yume about the newest version. It's signed, and Yume ignores it if anything was changed. |
| `SHA256SUMS.txt` | Checksums of the newest files |
| `THIRD_PARTY_LICENSES.md` | mpv and everything else that Yume includes, with licenses and source code |

The source code of Yume itself isn't public. mpv 0.42.0, which comes with it, is free software
under the GPL: [source code](https://github.com/mpv-player/mpv/tree/v0.42.0).
