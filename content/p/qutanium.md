---
title: Qutanium
section: Qt
description: "A Qt-based application manager inspired on Obtainium"
releases: false
demo: 1
---

A Qt-based application manager inspired on Obtainium

tracks release repositories, detects updates, and downloads/installs tarballs or
standalone executables.

## Features:

- Track apps from GitHub, GitLab, Gitea, or Forgejo (including self-hosted instances)
- Executable or Tarball install modes, with automatic extraction and optional output renaming
- Regex filtering on release title, release body, and asset filename, plus minimum-version gating
- Prerelease/draft handling and flexible version-string detection (tag vs. release title/name)
- Pre/post-install shell scripts
- Automatic or manual update checks, with optional auto-download and auto-install
- Desktop entry (.desktop file) generation
- Optional System tray icon with update notifications
- Search, filter, and sort in the main app list
- Per entry custom headers, auth token override, timeout, and retry settings

## Requirements:

- [`Qt6`](https://github.com/qt/qtbase)
- [`libarchive`](https://www.libarchive.org)
- [`CMake`](https://cmake.org/) (build only)

## Build

```sh
git clone https://codeberg.org/itszariep/qutanium
cd qutanium
```

```sh
cmake -B build
cmake --build build
```