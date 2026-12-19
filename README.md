# Personal Linux configuration

Choose the machine before restoring shell files. Both run Ubuntu 26.04.

| Device | Profile |
| --- | --- |
| Main desktop | [amd-ubuntu](amd-ubuntu/README.md) |
| Lenovo IdeaPad laptop | [ubuntu-main](ubuntu-main/README.md) |

## Start with an AI assistant

Replace the device name when setting up the laptop.

> Help me restore amd-ubuntu. Read AGENTS.md, this README and the device notes. Inspect the machine and compare the saved files with my current configuration. Show me what's missing, what would change and any incompatible paths. Wait for my approval before installing or replacing anything. Then verify the result and tell me where the backups are.

## Shared setup checklist

- Install Git, curl, Bash, Zsh, tmux, bc, Vim, Neovim, fzf and ripgrep as needed. The tmux configuration uses bc for version checks. Check whether the desktop session supports xclip before relying on it.
- Set up Oh My Zsh with the bira theme and Git plugin. Add zsh-users/zsh-autosuggestions, zsh-users/zsh-syntax-highlighting and jeffreytse/zsh-vi-mode under the Oh My Zsh custom plugins directory. Enable fzf integration for both shells.
- Install vim-plug for both editors. After restoring the files, run `:PlugInstall` in each editor. Check fuzzy search and Ctrl+h/j/k/l navigation between editor splits and tmux panes.
- Check which development tools are needed. The profiles reference Rust/Cargo, Go, Miniconda and nvm. Bash sources `~/.cargo/env` directly. Check for missing files and adjust local paths before starting a new shell.
- For Node.js projects, check the project's Node and package manager requirements before installing Node.js or Yarn. Prefer the existing nvm setup when available.

## Restore and back up

Back up existing files outside the checkout before running installers that edit shell files. Compare again after installation and merge local changes. Keep an existing terminal open until both shells start cleanly.

| Repository file | Destination |
| --- | --- |
| Selected device's `.bashrc` and `.zshrc` | `~/.bashrc` and `~/.zshrc` |
| [.tmux.conf](.tmux.conf) | `~/.tmux.conf` |
| [.vimrc](.vimrc) | `~/.vimrc` |
| [init.vim](init.vim) | `${XDG_CONFIG_HOME:-$HOME/.config}/nvim/init.vim` |

To refresh the snapshots, follow the table in reverse. Save shell files only in the matching device directory. Review the diff and any new files for credentials, private hosts and unrelated installer changes before committing.

## Optional and historical settings

- For container development, check whether Docker Engine, its CLI, containerd and Compose are needed. Treat Docker group membership as a separate decision.
- Compare [system Vim settings](etc/vim/) with `/etc/vim/` only if user settings are insufficient.
- For X11 mouse scrolling, compare [.imwheelrc](.imwheelrc) with `~/.imwheelrc` and [startup.conf](imwheel/startup.conf) with `/etc/X11/imwheel/startup.conf`. Also see [Fusuma gestures](fusuma/config.yml), the [input method keymap](ubuntu/keymap.txt) and [Ubuntu Settings](https://github.com/yuichiroaoki/configuration/wiki/Ubuntu).
- The old Kali and Google Compute Engine setups shared shell and editor tools. Neither has a dedicated profile here. Reassess dependencies for those environments before reusing desktop settings.
