# amd-ubuntu

Main desktop running Ubuntu 26.04. Follow the [shared checklist](../README.md) with this [.bashrc](.bashrc) and [.zshrc](.zshrc).

- Check for build-essential, Clang, htop, ripgrep and GNOME Extension Manager from the previous desktop setup.
- Zsh enables the tmux plugin. The `nv` alias runs `nvim`, so verify that the executable is on PATH.
- Both shells source `~/.local/bin/env`. Identify the tool providing it or guard the source line locally if the file is absent.
- For STM32 development, check that Bash's `STM32_PRG_PATH` and the Zsh PATH entry point to the installed STM32CubeProgrammer bin directory. Check the Poetry alias in Bash if using Poetry.
- Verify that `jk` exits insert mode in Zsh and that `nv` opens the shared Neovim configuration.
