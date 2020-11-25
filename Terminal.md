## alacritty

I use alacritty. The color theme is integrated [via a pywal template](https://github.com/avindra/dotfiles/blob/7882a317043f8d7635b6244e1e92b2c6f89d5be4/.config/wal/templates/alacritty.yml#L228-L252).

If you have the [Rust toolchain](https://rustup.rs/) installed, run `cargo install alacritty` to get the terminal.

It's [not as nimble as urxvt](https://github.com/alacritty/alacritty/issues/241#issuecomment-720331714), but the features are probably worth it.

## :wave:  rxvt-unicode (urxvt): a robust, lightweight terminal

The terminal I used for a few years was [rxvt-unicode](http://software.schmorp.de/pkg/rxvt-unicode.html). It has a daemon mode which is included in `.xinitrc`. Client windows attach to the daemon, which results in much less memory usage overall. One of key weaknesses of urxvt is around fonts:

 * emojis do not render in their usual artistic flavorings, but there is some basic support for rendering the shapes.
 * a number of fonts are not usable, but you can eventually find one that works
 * getting 24-bit color requires a patch which is not generally applied in released builds

## Other terminal emulators I like

 * [LXterminal](https://wiki.lxde.org/en/LXTerminal): good feature set, very configurable (with graphical menus).
 * [cool-retro-term](https://github.com/Swordfish90/cool-retro-term): cool effects for archival purposes. is not the practical choice
 * [hyper](https://github.com/vercel/hyper): JavaScript terminals. Disclosure: I last used version 2 or 1
 * [xterm](https://en.wikipedia.org/wiki/Xterm): been around forever, works great
 * [xfce4-terminal](https://wiki.archlinux.org/index.php/Xfce#Terminal_color_themes_or_palettes): Graphical driven config with good support for theming
 * [iTerm2](https://www.iterm2.com/) (_for MacOS_): still a good replacement for vanilla MacOS Terminal
 * [xiate](https://www.uninformativ.de/git/xiate/file/README.html): minimal term with good feature set (uses gtk3, vte)

Additionally, there are some exciting new terminal emulators under development that run on GPU:

 * [kitty](https://github.com/kovidgoyal/kitty): GPU terminal written in Python+C 
 * [alacritty](https://github.com/alacritty/alacritty): GPU based term written in Rust

I have tried both and are too RAM heavy for my liking (close to 100MB for each instance), but maybe users who only have a single Terminal available at a time would benefit from using it.

## Windows

If you must use Windows, there are a few programs that you should add:

 * [git for windows](https://github.com/git-for-windows/git/releases/latest) source of coreutils and the core POSIX environment
 * [SuperPutty](https://github.com/jimradford/superputty) with a little bit of puTTy setting tweaking, it is the ultimate for the `ssh` connected terminal users. 
 * [cmder](https://cmder.net/) (and its base [ConEmu](https://github.com/Maximus5/ConEmu)) are essential for a good console experience on Windows

Alternatively, you can live inside of a WSL environment if your CPU supports virtualization (i.e., use the normal environment with WSL as an intermediate in the substrate, and project it onto [VcXsrv](https://sourceforge.net/projects/vcxsrv/) or comparable).

Finally, one may opt for the final release of WSL 1.0 (and perhaps an outdated patchset of Windows 10). The first WSL implementation operated entirely on the level of syscalls. This which was a much more subtle approach that Microsoft has now abandoned, as WSL 2 now simply [requires enabling Hyper-V](https://docs.microsoft.com/en-us/windows/wsl/compare-versions) and running a managed vm. It is unclear what the status on integration between the operating systems looks like and I haven't tried WSL 2.0 yet.