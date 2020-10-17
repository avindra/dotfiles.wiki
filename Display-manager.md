I use `LightDM`, which is less resource intensive than GDM. As of Oct 2020, it uses about 17MB on boot, which is drastically less than GDM would use (and GDM adds a lot of processes to the tree as well). I recommend using it with [`lightdm-gtk-greeter`](https://github.com/Xubuntu/lightdm-gtk-greeter).

On openSUSE, the display manager can be set interactively using `sudo update-alternatives --config default-displaymanager`. ([Docs](
https://en.opensuse.org/SDB:Change_Display_Manager#Setting_the_new_default)).