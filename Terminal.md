The terminal I use is [rxvt-unicode](https://wiki.archlinux.org/index.php/rxvt-unicode). It has a daemon mode which is included in `.xinitrc`. Client windows attach to the daemon, which results in much less memory usage overall.

[alacritty](https://github.com/alacritty/alacritty) is one to keep an eye on, and I may use it if the memory requirements and some form of IPC for multiple terminals is implemented.

## Other terminal emulators I like

 * [LXterminal](https://wiki.lxde.org/en/LXTerminal): good feature set, very configurable (with graphical menus).
 * [cool-retro-term](https://github.com/Swordfish90/cool-retro-term): cool effects for archival purposes. is not the practical choice
 * [hyper](https://github.com/vercel/hyper): JavaScript terminals. Disclosure: I last used version 2 or 1
 * [xterm](https://en.wikipedia.org/wiki/Xterm): been around forever, works great

## Windows

If you must use Windows, there are a few programs that you should add. WSL, as of it's WSL "2" implementation, is tolerable if your CPU supports virtualization.

 * [git for windows](https://github.com/git-for-windows/git/releases/latest) source of coreutils and the core POSIX environment
 * [SuperPutty](https://github.com/jimradford/superputty) with a little bit of puTTy setting tweaking, it is the ultimate for the `ssh` connected terminal users. 
 * [cmder](https://cmder.net/) (and its base [ConEmu](https://github.com/Maximus5/ConEmu)) are essential for a good console experience on Windows
