# Dotfiles

Managed entirely by [mise](https://mise.jdx.dev): tools, dotfiles, and machine bootstrap.

## Layout

Stow style: each top-level directory is a package whose tree mirrors `$HOME`,
with `dot-` prefixes becoming `.`. Each package is a `[dotfile_groups.<name>]`
in [`mise.toml`](mise.toml).

```
zsh/dot-zshenv                 -> ~/.zshenv
zsh/dot-config/zsh/dot-zshrc   -> ~/.config/zsh/.zshrc
nvim/dot-config/nvim/init.lua  -> ~/.config/nvim/init.lua
```

Files are linked one by one. Directories you add files to in place (zsh
`funcs`, nvim `lua`, ...) are linked whole via each group's `entries`.
Directories that are not declared groups (e.g. `systems/`) are never deployed.

`~/.config/mise` is a symlink to this repo, so [`mise.toml`](mise.toml) is mise's
global config: tools, settings, dotfile groups and bootstrap all live there.

## New machine (macOS or Linux)

```bash
curl https://mise.run | sh
~/.local/bin/mise bootstrap \
  --from https://github.com/Chasbob/dotfiles.git \
  --from-dir ~/.config/dotfiles \
  --config-dir .
```

## Day to day

```bash
mise dot status              # what is out of date
mise dot apply               # deploy (add --prune to remove links for deleted files)
mise dot add --group <pkg> ~/.config/foo   # start managing a file in a package
mise bootstrap --update      # pull this repo and re-apply everything
```
