## Zypper

As an openSUSE user, I use [`zypper`](https://en.opensuse.org/SDB:Zypper_manual#COMMANDS) to install packages.

```bash
$ zypper --no-refresh install --no-recommends \
  fish alacritty \
# Note: more compl pkgs may be available via fisher
  ripgrep-fish-completion alacritty-fish-completion \
  feh fzf \
  rofi scrot dunst \
  lightdm picom i3-gaps i3status rxvt-unicode \
  xlockmore \
  playerctl \
# Got vim fingers?
  ranger neovim
```

I assume Python is on the system, and so you run:

```bash
$ pip install --user \
 pywal \
 # pywal is an "auto-ricer" that provides generated color schemes given an input image
 bumblebee-status
 # bumblebee-status is used for the taskbar
```