## alacritty

I use [alacritty](https://github.com/alacritty/alacritty), a new (2016) emulator written in Rust that targets the GPU for rendering. The color theme is integrated [via a pywal template](https://github.com/avindra/dotfiles/blob/7882a317043f8d7635b6244e1e92b2c6f89d5be4/.config/wal/templates/alacritty.yml#L228-L252) (*rather than [ACE replacement hack](https://github.com/egeesin/alacritty-color-export/blob/master/script.sh#L60)). A workaround is applied so that `CTRL+K` resets the scrollback and data buffer correctly.

If you have the [Rust toolchain](https://rustup.rs/) installed, run `cargo install alacritty` to get the terminal.

:warning: Current problems with alacritty (as of `0.6.0`):

 * It's [not as nimble as other emulators](https://github.com/alacritty/alacritty/issues/241#issuecomment-720331714)
 * [High memory demands](https://github.com/alacritty/alacritty/issues/2528)
 * [No support for pooling resources](https://github.com/alacritty/alacritty/issues/607) across [multiple instances](https://github.com/alacritty/alacritty/issues/241) of the terminal.
 * [Requires a workaround](https://gist.github.com/avindra/dd2c6f14ec6e03b05261d370ef60c9d8) for reset escape sequence to work correctly.

## :wave:  rxvt-unicode (urxvt): a robust, lightweight terminal

The terminal I used for a few years was [rxvt-unicode](http://software.schmorp.de/pkg/rxvt-unicode.html). It has a daemon mode which is included in `.xinitrc`. Client windows attach to the daemon, which results in much less memory usage overall. One of key weaknesses of urxvt is around fonts:

 * emojis do not render in their usual artistic flavorings, but there is some basic support for rendering the shapes.
 * a number of fonts are not usable, but you can eventually find one that works
 * getting 24-bit color requires a patch which is not generally applied in released builds

## Other terminal emulators I like

 * [kitty](https://github.com/kovidgoyal/kitty): GPU terminal written in Python+C. About as heavy as Alacritty.
 * [LXterminal](https://wiki.lxde.org/en/LXTerminal): good feature set, very configurable (with graphical menus).
 * [cool-retro-term](https://github.com/Swordfish90/cool-retro-term): cool effects for archival purposes. is not the practical choice
 * [hyper](https://github.com/vercel/hyper): JavaScript terminals. Disclosure: I last used version 2 or 1
 * [xterm](https://en.wikipedia.org/wiki/Xterm): been around forever, works great
 * [xfce4-terminal](https://wiki.archlinux.org/index.php/Xfce#Terminal_color_themes_or_palettes): Graphical driven config with good support for theming
 * [iTerm2](https://www.iterm2.com/) (_for MacOS_): still a good replacement for vanilla MacOS Terminal

## Windows

If you must use Windows, there are three distinct ways to setup your base development environment. You must select one. The best solutions are provided first.

### Git-for-Windows provided base environment

This route is a good option for developers who want the latest features from `git`, and a well-composed userland-only bootstrap of a unix environment. There is `0` virtualization required for this solution.

 * [git for windows](https://github.com/git-for-windows/git/releases/latest) source of coreutils and the core POSIX environment
 * [cmder](https://cmder.net/) (and its base [ConEmu](https://github.com/Maximus5/ConEmu)) are essential for a good console experience on Windows.
   * :information_source: If you installed Git already, then get the `mini` version of cmder to avoid having a  :warning:  duplicate shell toolchain.

### WSL 2.0: accepting a managed environment

If your CPU supports virtualization, you can use the _currently_-supported implementation of WSL at Microsoft. I haven't tried WSL 2.0 myself, but I have seen reports that projecting to [VcXsrv](https://sourceforge.net/projects/vcxsrv/) are still working (they have worked since 1.0 days). 

### WSL 1.0: a landmark achievement

Finally, one may opt for the final release of WSL 1.0 (and perhaps an outdated patchset of Windows 10). The first WSL implementation operated entirely on the level of syscalls. This was a much more subtle approach that Microsoft has now abandoned, as WSL 2 now simply [requires enabling Hyper-V](https://docs.microsoft.com/en-us/windows/wsl/compare-versions) and running a managed vm.

This has one upside that you can use docker through the managed WSL vm, but an obvious downside of abandoning an effort to truly merge the interfaces. At one point, there was a plan for example, for `ps` to be able to see Windows processes, and conversely, for Windows processes to be able to see the linux ones. I assume it all fell apart when some  person(s) started screaming about potential misuses of the subsystems. The problem is compounded if the Windows engineers are not supported or motivated to work such projects.

### Other interesting programs for Windows

 * [winget](https://github.com/microsoft/winget-cli), which should be built in to Windows 10 by default, is Microsoft's answer to [chocolatey](https://chocolatey.org/).
 * [SuperPutty](https://github.com/jimradford/superputty) with a little bit of [puTTy](https://www.chiark.greenend.org.uk/~sgtatham/putty/) setting tweaking, it is the ultimate for the `ssh` connected terminal users. Users who only connect to linux machines remotely may prefer using SuperPutty exclusively instead of using WSL or Cygwin.
