# Programs

Some of the required packages are installed through the package manager(s) of various programming languages.

## Go

[dir](https://github.com/avindra/dirp/releases/tag/0.1) has been ported to a package named [`dirp`](https://github.com/avindra/dirp/wiki).

It can be installed using [a variety of methods](https://github.com/avindra/dirp/wiki/Installation).

## Python

I assume Python is on the system, and so you run:

```bash
$ pip install --user \
 pywal \
 # pywal is an "auto-ricer" that provides generated color schemes given an input image
 bumblebee-status
 # bumblebee-status is used for the taskbar
```

ℹ️ `bumblebee-status` is only used with i3 on X11.

## Zypper

As an [openSUSE](https://dra.vin/vidya/comp/suselinux.html) user, I use `zypper` to install packages.

```bash
$ zypper --no-refresh install --no-recommends \
  fish fzf fd kitty jq \
  procps-uptime which bat \
  rofi flameshot dunst \
  playerctl \
# Got vim fingers?
  ranger w3m-inline-image vim \
# reduce load on wolfram/alpha or google for a wide set of basic conversions, and protect your privacy
  units
```

X11
```bash
$ zypper --no-refresh install --no-recommends \
  xlockmore xdotool feh \
  lightdm picom i3 i3status
```

Wayland
```bash
$ zypper --no-refresh install --no-recommends \
  wl-clipboard rwpspread \
  waybar \
  hyprland hyprpaper
```