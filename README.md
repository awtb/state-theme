# State

A flat, low-noise dark theme for [Zed](https://zed.dev).

- One background (`#202020`) for the editor, panels, tab bar, title bar and status bar.
- Faint borders instead of contrasting panel shades.
- Italic comments, neutral grey inline blame and inlay hints, muted amber for modified files.

## Install

As a dev extension: run `zed: install dev extension` from the command palette and pick this folder, then choose **State** in `theme selector: toggle`.

Or without the extension: copy `themes/state.json` to `~/.config/zed/themes/` and select **State**.

## iTerm2

`iterm2/State.itermcolors` is the same palette as an iTerm2 color preset: the theme's terminal ANSI colors, the `#202020` background, and the editor's foreground, cursor and selection. Bright black is lifted from `#404040` to `#666666` so shell autosuggestions and dim text stay readable.

Double-click the file (or `open iterm2/State.itermcolors`) to import it, then pick **State** under Settings → Profiles → Colors → Color Presets.

## Credits

Derived from the dark variant of [Slate](https://github.com/someone13574/zed-slate-theme) by Owen Law; the syntax palette is Slate's. Slate is MIT-licensed.
