---
### rxvt-unicode (urxvt): a robust, lightweight terminal
---
The terminal I used for a few years was [rxvt-unicode](http://software.schmorp.de/pkg/rxvt-unicode.html). It has a daemon mode which is included in `.xinitrc`. Client windows attach to the daemon, which results in much less memory usage overall. One of key weaknesses of urxvt is around fonts:

 * emojis do not render in their usual artistic flavorings, but there is some basic support for rendering the shapes.
 * a number of fonts are not usable, but you can eventually find one that works
 * getting 24-bit color requires a patch which is not generally applied in released builds

Still, `rxvt-unicode` is a fine emulator, and my favorite terminal to use especially in environments that have limited RAM.

---
### Alacritty: low latency terminal emulator
---
I currently use [alacritty](https://github.com/alacritty/alacritty), a terminal emulator started in 2016 that targets the GPU. The color theme is integrated [via a pywal template](https://github.com/avindra/dotfiles/blob/7882a317043f8d7635b6244e1e92b2c6f89d5be4/.config/wal/templates/alacritty.yml#L228-L252).

Templating externally is possible (e.g. [ACE replacement hack](https://github.com/egeesin/alacritty-color-export/blob/master/script.sh#L60)).  A workaround is applied so that `CTRL+K` resets the scrollback and data buffer correctly.

If you have the [Rust toolchain](https://rustup.rs/) installed, run `cargo install alacritty` to get the terminal.

:warning: major problems Alacritty users face (as of `0.7.1`):

 * It's [not as nimble as other emulators](https://github.com/alacritty/alacritty/issues/241#issuecomment-720331714)
 * [High RAM demands](https://github.com/alacritty/alacritty/issues/2528) (as much as `99mb` per instance)
   - most unusual considering host language is Rust
 * [No support for pooling resources](https://github.com/alacritty/alacritty/issues/607) across [multiple instances](https://github.com/alacritty/alacritty/issues/241) of the terminal.
 * [Requires a workaround](https://gist.github.com/avindra/dd2c6f14ec6e03b05261d370ef60c9d8) for reset escape sequence to work correctly.

---
### Other interesting terminal emulator applications
---

 * [kitty](https://github.com/kovidgoyal/kitty): GPU terminal written in Python+C. About as heavy as Alacritty.
 * [LXterminal](https://wiki.lxde.org/en/LXTerminal): good feature set, very configurable (with graphical menus).
 * [cool-retro-term](https://github.com/Swordfish90/cool-retro-term): cool effects for archival purposes. is not the practical choice
 * [hyper](https://github.com/vercel/hyper): JavaScript terminals. Disclosure: I last used version 2 or 1, when vercel was still called zeit
 * [xterm](https://en.wikipedia.org/wiki/Xterm): been around forever, works great
 * [xfce4-terminal](https://wiki.archlinux.org/index.php/Xfce#Terminal_color_themes_or_palettes): Graphical driven config with good support for theming
 * [iTerm2](https://www.iterm2.com/) (_for MacOS_): still a good replacement for vanilla MacOS Terminal

See the [Windows](https://github.com/avindra/dotfiles/wiki/Windows) page for Windows programs.