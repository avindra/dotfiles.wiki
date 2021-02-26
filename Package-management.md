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
 bumblebee-status
 # bumblebee-status is used for the taskbar
```

## openSUSE

openSUSE Tumbleweed is a well rounded rolling release linux distribution. Here are some tips:

 * NVIDIA users beware, for the [Nvidia driver goes through cycles of requiring manual install](https://en.opensuse.org/SDB:NVIDIA_the_hard_way#Install_the_driver). If you need to switch to a short-lived driver for new kernel support, you are SOL if you want standard, regular updates as you are now required to recompile the NVIDIA modules if updates contain a new kernel snapshot.
   * An alternative: prevent kernel updates temporarily by locking the kernel with `zypper al kernel-default`.
      * You can update the rest of your programs normally while the driver makes its way over to the stable release channel.
      * Remember to remove the lock if you use this approach.
 * If you want to get involved in the management of software repositories, [see "How to Contribute to Factory"](https://en.opensuse.org/openSUSE:How_to_contribute_to_Factory) for specific tips on commands and procedures for moving things along.

Sometimes, the driver just needs to be reinstalled after certain kernel updates. That can be done with:

```sh
sudo zypper in --force `rpm -qa "nvidia-gfx*kmp*"`
```

<!-- Source: https://www.reddit.com/r/openSUSE/comments/lsbl0t/zypper_dub_breaks_tumbleweed_xorg/goqh54n/ -->

## Zypper

As an openSUSE user, I use [`zypper`](https://en.opensuse.org/SDB:Zypper_manual#COMMANDS) to install packages.

```bash
$ zypper --no-refresh install --no-recommends \
  fish alacritty \
# Note: more compl pkgs may be available via fisher
  ripgrep-fish-completion alacritty-fish-completion \
  feh fzf \
  rofi scrot dunst \
  lightdm picom i3-gaps i3status \
  xlockmore \
  playerctl \
# Got vim fingers?
  ranger vim \
# reduce load on wolfram/alpha or google for a wide set of basic conversions, and protect your privacy
  units
```