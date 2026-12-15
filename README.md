# State

[![License: MIT](https://img.shields.io/badge/license-MIT-c9ae75?style=flat-square&labelColor=17191d)](LICENSE)
[![Version 0.5.1](https://img.shields.io/badge/version-0.5.1-8ff0a4?style=flat-square&labelColor=17191d)](zed/extension.toml)
[![Zed theme](https://img.shields.io/badge/Zed-theme-62a0ea?style=flat-square&labelColor=17191d&logo=zedindustries&logoColor=white)](#zed)
[![VS Code theme](https://img.shields.io/badge/VS%20Code-theme-62a0ea?style=flat-square&labelColor=17191d)](#vs-code)
[![iTerm2 preset](https://img.shields.io/badge/iTerm2-preset-62a0ea?style=flat-square&labelColor=17191d&logo=iterm2&logoColor=white)](#iterm2)

A flat, low-noise dark theme for [Zed](https://zed.dev), [VS Code](https://code.visualstudio.com) and [iTerm2](https://iterm2.com).

![State Graphite in Zed](screenshots/zed-graphite.png)

## Features

- **One background.** A single color (`#17191d` in State Graphite) for the editor, panels, tab bar, title bar and status bar.
- **Six variants.** **State Graphite** on a cool charcoal `#17191d`, **State Ash** on a lighter neutral `#202020`, **State Midnight** on a deep blue-black `#0d1117`, **State Black** on pure `#000000`, **State Indigo** on a violet-tinted `#1a1b26`, and **State Carbon** on a neutral near-black `#121212`. Everything else is identical.
- **Faint borders** instead of contrasting panel shades.
- **Quiet details.** Italic comments, neutral grey inline blame and inlay hints, muted amber for modified files.
- **Same palette everywhere.** The editor themes and the terminal preset share one set of colors.

## Variants

All six variants in Zed, on the same file. Only the background and the greys derived from it change.

| State Graphite · `#17191d` | State Ash · `#202020` |
| :---: | :---: |
| ![State Graphite](screenshots/zed-graphite.png) | ![State Ash](screenshots/zed.png) |
| **State Midnight · `#0d1117`** | **State Black · `#000000`** |
| ![State Midnight](screenshots/zed-midnight.png) | ![State Black](screenshots/zed-black.png) |
| **State Indigo · `#1a1b26`** | **State Carbon · `#121212`** |
| ![State Indigo](screenshots/zed-indigo.png) | ![State Carbon](screenshots/zed-carbon.png) |

## Palette

| Color | Hex | Used for |
| :---: | --- | --- |
| ![](https://img.shields.io/badge/-%20-17191d?style=flat-square) | `#17191d` | Background, everywhere (State Graphite) |
| ![](https://img.shields.io/badge/-%20-202020?style=flat-square) | `#202020` | Background, everywhere (State Ash) |
| ![](https://img.shields.io/badge/-%20-0d1117?style=flat-square) | `#0d1117` | Background, everywhere (State Midnight) |
| ![](https://img.shields.io/badge/-%20-000000?style=flat-square) | `#000000` | Background, everywhere (State Black) |
| ![](https://img.shields.io/badge/-%20-1a1b26?style=flat-square) | `#1a1b26` | Background, everywhere (State Indigo) |
| ![](https://img.shields.io/badge/-%20-121212?style=flat-square) | `#121212` | Background, everywhere (State Carbon) |
| ![](https://img.shields.io/badge/-%20-c061cb?style=flat-square) | `#c061cb` | Keywords |
| ![](https://img.shields.io/badge/-%20-ffbe6f?style=flat-square) | `#ffbe6f` | Functions |
| ![](https://img.shields.io/badge/-%20-f99186?style=flat-square) | `#f99186` | Strings |
| ![](https://img.shields.io/badge/-%20-8ff0a4?style=flat-square) | `#8ff0a4` | Types, numbers |
| ![](https://img.shields.io/badge/-%20-99c1f1?style=flat-square) | `#99c1f1` | Variables, properties |
| ![](https://img.shields.io/badge/-%20-62a0ea?style=flat-square) | `#62a0ea` | Constants, operators |
| ![](https://img.shields.io/badge/-%20-77767b?style=flat-square) | `#77767b` | Comments |
| ![](https://img.shields.io/badge/-%20-c9ae75?style=flat-square) | `#c9ae75` | Modified files |

## Install

### Zed

As a dev extension: run `zed: install dev extension` from the command palette and pick the `zed/` folder, then choose one of the **State** variants in `theme selector: toggle`.

Or without the extension: copy `zed/themes/state.json` to `~/.config/zed/themes/` and select one of the **State** variants; the file holds all six.

### VS Code

Link the folder into your extensions directory and reload VS Code, then pick one of the **State** variants in `Preferences: Color Theme`:

```sh
ln -s "$PWD/vscode" ~/.vscode/extensions/state-theme
```

Or package it with `npx @vscode/vsce package` inside `vscode/` and install the resulting `.vsix`.

The port covers the flat single-color chrome, the faint borders, the syntax palette (TextMate scopes plus semantic tokens) and the terminal ANSI colors.

### iTerm2

Double-click one of the `.itermcolors` files in `iterm2/` (or `open` it from a shell) to import, then pick the matching preset under Settings → Profiles → Colors → Color Presets.

The preset carries the theme's terminal ANSI colors, the variant's background, and the editor's foreground, cursor and selection.

![State Ash in iTerm2](screenshots/iterm2.png)

## Repository layout

| Folder    | What it is                                           |
| --------- | ---------------------------------------------------- |
| `zed/`    | Zed extension. The source of truth for the palette.  |
| `vscode/` | VS Code extension, ported from the Zed theme.        |
| `iterm2/` | iTerm2 color preset with the same terminal palette.  |

## Credits

Derived from the dark variant of [Slate](https://github.com/someone13574/zed-slate-theme) by Owen Law; the syntax palette is Slate's.

## License

[MIT](LICENSE). Slate is also MIT-licensed, and its copyright notice is kept in the license file.
