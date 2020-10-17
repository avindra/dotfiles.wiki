I use [`LightDM`](https://wiki.archlinux.org/index.php/LightDM), which is less resource intensive than GDM. As of Oct 2020, it uses about 17MB on boot, which is drastically less than GDM would use (note that GDM also creates additional processes for its functioning).

I recommend using [`lightdm-gtk-greeter`](https://github.com/Xubuntu/lightdm-gtk-greeter), which is the default greeter, unless specified otherwise. ([\[1\]](https://wiki.archlinux.org/index.php/LightDM#Greeter)). openSUSE, Linux Mint and others may be using the slick greeter by default, so you should change it.

On openSUSE, the display manager can be set interactively using `sudo update-alternatives --config default-displaymanager`. ([Docs](
https://en.opensuse.org/SDB:Change_Display_Manager#Setting_the_new_default)).