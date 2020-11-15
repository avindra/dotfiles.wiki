## Dependencies

MacOS still lacks a native package manager. It has a number of inconsistencies from a typical free software distribution. Therefore:

1. [Install Homebrew](https://brew.sh/#install)
2. `brew install iterm2 fish git bash bash-completion fzf coreutils`†

You may want to `chsh -s` to the later bash from Homebrew for newer Bash features and avoiding the ZSH default.

(optional) Coding tools:

3. `brew install planck neovim deno ripgrep`

(optional) Apps:

4. `brew install firefox google-chrome visual-studio-code`

†  MacOS has some of these preinstalled, but often on outdated patchsets (for example, Big Sur still ships with Bash 3 due to a license related legal concern. Bash 5 has been released).

## :coffin: ChunkWM is dead

MacOS support was impl around 2017 (probably for El Capitan due to corporate lag). At the time, **ChunkWM** was the de facto WM experience for MacOS. Nowadays, you would want [Yabai](https://github.com/koekeishiya/yabai), which I imagine is as good or even better than ChunkWM since it is also from koekishiya.

Yabai [requires removing Apple security gates](https://github.com/koekeishiya/yabai/wiki/Disabling-System-Integrity-Protection), and [a complicated setup](https://github.com/koekeishiya/yabai/wiki/Installing-yabai-(latest-release)). That is, it's very similar to the ChunkWM setup.