## Dependencies

MacOS still lacks a native package manager. It has a number of inconsistencies from a typical free software distribution. Therefore:

1. [Install Homebrew](https://brew.sh/#install)
2. `brew install iterm2 fish git bash bash-completion fzf coreutils`†

You may want to `chsh -s` to the later bash from Homebrew for newer Bash features and avoiding the ZSH default.

(optional) Coding tools:

3. `brew install planck neovim deno ripgrep`

(optional) Apps:

4. `brew install firefox google-chrome visual-studio-code`

†  MacOS has some of these preinstalled, but often on outdated patchsets (for example, Big Sur still ships with Bash 3 due to a license related legal concern. Bash 5 has been released). It is likely that this, combined with the overwhelming adoption of OhMyZSH and similar frameworks have led Apple to choose ZSH as the default shell.

By adopting ZSH, they circumvent their legal problem as ZSH has similar modern features comparable to up-to-date Bash releases. As a programmer though, you should wonder why _not_ try something new like [elvish](https://github.com/elves/elvish) or other shells under development? It seems clear from using Fish that there is room for improvement in the shell. Just beware :warning: that On MacOS, [changing to so-called "exotic" shells requires janky workarounds](https://github.com/avindra/dotfiles/wiki/MacOS:-Changing-to-%22non-standard%22-shells).

## Install window manager (Yabai)

[Yabai](https://github.com/koekeishiya/yabai) is the best (and one of the only) tiling WM for MacOS. The config and layout behavior is closely designed after [bspwm](https://github.com/baskerville/bspwm) and [sxhkd](https://github.com/baskerville/sxhkd). Note that Yabai pairs with [skhd](https://github.com/koekeishiya/skhd). The separate hotkey daemon has a design where keybindings are not [strictly bound to one](https://en.wikipedia.org/wiki/Vendor_lock-in) particular window manager.

Yabai [requires removing Apple security gates](https://github.com/koekeishiya/yabai/wiki/Disabling-System-Integrity-Protection) in order for all features to work properly, and [a complicated setup](https://github.com/koekeishiya/yabai/wiki/Installing-yabai-(latest-release)). That is, it's very similar to the ChunkWM setup (see notes below).

Once the painful setup is done, it's well worth it. You end up with a Tiling window management experience, but without greatly disturbing the native MacOS user interface.

## :coffin: ChunkWM is dead, long live Yabai

MacOS support was first implemented around 2017 (probably for El Capitan due to corporate lag). At the time, **ChunkWM** was the de facto WM experience for MacOS. koekishiya is the author of chunkwm, and he has a habit (so far) of renaming the WM every few major MacOS releases. Migrating from [ChunkWM to Yabai](https://github.com/avindra/dotfiles/commit/3fcd54134ba3fde034c635802e173abe006e0a9d) for example, is not too bad because many configuration strings are invariant between the two.