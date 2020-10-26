## Dependencies

MacOS still lacks a native package manager. It has a number of inconsistencies from a typical free software distribution. Therefore:

1. [Install Homebrew](https://brew.sh/#install)
2. `brew install git bash bash-completion fzf coreutils`†

Remember to `chsh -s` to the later bash from Homebrew to avoid defaulting to ZSH.

(optional) Coding tools:

3. `brew install planck neovim node`

(optional) Apps:

4. `brew install firefox iterm2`

†  MacOS has some of these preinstalled, but often on outdated patchsets (for example, Big Sur still ships with Bash 3 due to a license related legal concern. Bash 5 has been released).

## ChunkWM frozen

MacOS support was impl around 2017. At the time, **ChunkWM** was the latest supported koekishiya effort. Nowadays, you would want [Yabai](https://github.com/koekeishiya/yabai), which I imagine is as good or even better than ChunkWM.

On Big Sur (OS 11+), you want Yabai, and there are active development quirks (replacing Dock for example):

 https://github.com/koekeishiya/yabai/issues/589

