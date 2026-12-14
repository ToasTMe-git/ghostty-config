# ghostty-config

My [Ghostty](https://ghostty.org/) terminal config.

- Font: Monocraft 12
- Theme: Catppuccin Mocha
- Window: 30% background opacity with blur, no decorations
- Cursor: block, no blink
- Shell integration: fish, copy-on-select to clipboard

## Install (plug and play)

```bash
mkdir -p ~/.config/ghostty && curl -fsSL https://raw.githubusercontent.com/ToasTMe-git/ghostty-config/main/config -o ~/.config/ghostty/config
```

Or from a clone:

```bash
mkdir -p ~/.config/ghostty
cp config ~/.config/ghostty/config
```

Or symlink it so edits stay in sync with your clone:

```bash
mkdir -p ~/.config/ghostty
ln -sf "$PWD/config" ~/.config/ghostty/config
```

Reload Ghostty (or restart the terminal) after installing.
