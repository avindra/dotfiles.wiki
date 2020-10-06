## What level to restart after changing code

There are two levels you can do this at. For a "light" restart, just run `i3-msg reload`. This mostly works for your configuration changes. If it doesn't, you can do `i3-msg restart` for a full blown restart of the window manager.

That being said, there is sometimes stale state that can build up in the X11 session itself. So sometimes, it is necessary to restart X. Keep in mind that restarting X will end all of the Graphical programs you have open. Assuming you are using systemd and one of the "big" distros, you'll most likely want to run `sudo systemctl restart display-manager`.

Alternatively, you can restart X11 by mashing CTRL+ALT+BACKSPACE a few times. This is a shortcut that has worked for years, and may very well stay around for a few more.