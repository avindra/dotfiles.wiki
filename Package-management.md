# Programs

Some of the required packages are installed through the package manager(s) of various programming languages.

## Go

[dir](https://github.com/avindra/dirp/releases/tag/0.1) has been ported to a package named [`dirp`](https://github.com/avindra/dirp/wiki). The fastest way to get the new binary is:

```sh
go get -u github.com/avindra/dirp
```

## Python

I assume Python is on the system, and so you run:

```bash
$ pip install --user \
 pywal \
 # pywal is an "auto-ricer" that provides generated color schemes given an input image
 bumblebee-status \
 # bumblebee-status is used for the taskbar
 ueberzug
 # ueberzug is for image previews in ranger
```

## Zypper

As an [openSUSE](https://dra.vin/vidya/comp/suselinux.html) user, I use `zypper` to install packages.

```bash
$ zypper --no-refresh install --no-recommends \
  fish alacritty \
# Note: more compl pkgs may be available via fisher
  ripgrep-fish-completion alacritty-fish-completion \
  feh fzf starship \
  rofi scrot dunst \
  lightdm picom i3-gaps i3status \
  xlockmore xdotool \
  playerctl \
# Got vim fingers?
  ranger vim \
# reduce load on wolfram/alpha or google for a wide set of basic conversions, and protect your privacy
  units
```
