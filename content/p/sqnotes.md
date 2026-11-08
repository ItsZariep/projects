---
title: SQNotes	
section: Qt
description: "Simple multi-tab Notes app made in Qt/KF6"
---

**S**imple **Q**t **Notes**: a multi-tab Markdown note editor with workspaces, continuation of [SGNotes](https://codeberg.org/itszariep/sgnotes)

## Features

- Multi-tab editing of Markdown notes, with syntax highlighting from KTextEditor
- Workspaces to keep your notes organized, with extra search paths
- Format menu for headers, bold, italic, code, quotes, lists, links and images
- Markdown table editor (same as [Phantom](https://codeberg.org/itszariep/phantom))
- Attach Pictures to each note (not inline)
- Full KTextEditor preferences (fonts, colors, folding, minimap...)

## Build

### Dependencies:
- [`Qt6`](https://github.com/qt/qtbase)
- [`KTextEditor`](https://invent.kde.org/frameworks/ktexteditor)
- [`KSyntaxHighlighting`](https://invent.kde.org/frameworks/syntax-highlighting)
- [`KConfig`](https://invent.kde.org/frameworks/kconfig)
- [`CMake`](https://cmake.org/) (build only)

> KF6 is required


**Build instructions**:

### Clone the repository

```bash
git clone https://codeberg.org/ItsZariep/SQNotes
cd SQNotes
```

### Build/Install

- Build
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -- -j$(nproc)
```
- Install
```bash
cmake --install build
```

### Packaging

`dpkg`/`rpm` packagers can use:

```bash
cpack -G DEB --config build/CPackConfig.cmake # or -G RPM
```

## Usage

```bash
sqnotes [workspace]
```

Passing a workspace name opens that workspace. If SQNotes is already running, the existing window switches to it.

## Help

See the [wiki](https://codeberg.org/ItsZariep/SQNotes/wiki/?action=_pages) for more information.
