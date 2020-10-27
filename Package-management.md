## Zypper

As an openSUSE user, I use `zypper` to install packages.

```bash
$ zypper --no-refresh install --no-recommends feh rofi \
  lightdm picom i3-gaps i3status \
  xlockmore scrot dunst \
  playerctl \
# Here are some additional software I find myself
# using regularly, for which you may have
# a perfectly suitable alternative.
  ranger fzf neovim
```

I assume Python is on the system, and so you run:

```bash
$ pip install --user \
 pywal \
 # pywal is an "auto-ricer" that provides generated color schemes given an input image
 bumblebee-status
 # bumblebee-status is used for the taskbar
```