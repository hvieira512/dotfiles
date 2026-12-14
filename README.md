# dotfiles

macOS, managed with GNU Stow, Rosé Pine Moon everywhere.

## New machine

```sh
git clone https://github.com/hvieira512/dotfiles.git ~/dotfiles
cd ~/dotfiles && ./bootstrap.sh
```

Installs Homebrew and the Brewfile (`KARABINER=1 ./bootstrap.sh` adds
Karabiner), moves the git identity from `~/.gitconfig` into the untracked
`config.user`, stows every package into `~`, builds the bat
theme cache and installs the herdr plugin. Safe to re-run.

## Packages

| Package                    | What                                                    |
| -------------------------- | ------------------------------------------------------- |
| `zsh`                      | vi mode, fzf, zoxide, aliases, `mqsub`                  |
| `herdr`                    | Ctrl+hjkl shared with nvim, rose-pine moon tab bar      |
| `nvim`                     | vim.pack config, plugins float to latest                |
| `ideavim`                  | nvim keymaps and options for DataGrip                   |
| `ghostty`                  | font, theme, translucency                               |
| `git`                      | delta with the vendored themes, rose-pine syntax        |
| `lazygit`, `lazydocker`    | matching borders and selection                          |
| `starship`                 | two-column layout, rose-pine palette, semantic git      |
| `bat`, `btop`, `superfile` | themes                                                  |
| `fastfetch`                | animated shiny Charizard on every new shell            |
| `claude`                   | notification hook and statusline script                 |
| `karabiner`                | caps lock and `§` remaps for the PT keyboard, opt-in   |

## Two identities

No identity is tracked, since this repo is public. The personal one lives in
`git/.config/git/config.user` (copy `config.user.example`, or let
`bootstrap.sh` create it from an existing `~/.gitconfig`) and is the global
default, so a stray clone outside `~/dev` is never stamped with the work
address. `~/dev` gets the work identity from `config.work` through an
`includeIf`, with `~/dev/personal/` falling back to `config.user`. Both files
are optional; git skips a missing include.

## Two machines

The Brewfile holds only what both machines use. Personal laptop apps stay out
of it; `brewdrift` lists what is installed here but not in the Brewfile.
Karabiner is opt-in (`KARABINER=1`) because only the iMac has the PT keyboard;
the MacBook has a US one and swaps caps lock in System Settings.
