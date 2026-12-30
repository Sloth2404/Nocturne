# Nocturne → Astel update bridge

This repository is **not** the active Astel project. It exists only as a legacy update bridge for
apps installed before the v1.8.48 repository rename.

- **Active repository, source and issues:** https://github.com/Sloth2404/Astel
- **Latest Astel release:** https://github.com/Sloth2404/Astel/releases/latest

## Why this repository exists

Astel v1.8.47 and older still query
`https://api.github.com/repos/Sloth2404/Nocturne/releases/latest` from their in-app updater and
only accept release assets hosted under `github.com/Sloth2404/Nocturne/releases/`.

The single **v1.8.49** release here serves `Astel-v1.8.49-release.apk` and `SHA256SUMS.txt` so
those installs can update in place from inside the app. v1.8.49 is signed with the same release
key, and its own updater targets `Sloth2404/Astel` directly for all future updates.

Please do not publish unrelated releases or source code here; use
[`Sloth2404/Astel`](https://github.com/Sloth2404/Astel) instead.
