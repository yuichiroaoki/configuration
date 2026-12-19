# ubuntu-main

Main Lenovo IdeaPad laptop running Ubuntu 26.04. Follow the [shared checklist](../README.md) with this [.bashrc](.bashrc) and [.zshrc](.zshrc).

- Both shells expect an executable Neovim AppImage at `~/nvim.appimage`. Check its runtime requirements on this Ubuntu release. If using a packaged Neovim instead, adjust both local aliases.
- Check the Zsh STM32 tools path under `~/program/downloaded/STMicroelectronics/bin` against the laptop installation.
- If restoring touchpad gestures, review the [Fusuma configuration](../fusuma/config.yml) and test for conflicts with desktop gestures.
- Test `nv` in both shells and verify that `jk` exits insert mode in Zsh.
