##  Config files

    ~/.config/sway/config - common config that includes all user and system config's
    ~/.config/sway/config.d/ - user defined config's (put your config's here to overwrite system's one)
    ~/.config/sway/variables.d/ - user defined variables for defalut apps and settings (put your own variables here)
    ~/.config/waybar/ - Waybar config's

    /etc/sway/config.d/ - system config's for autostart applications and settings
    /etc/sway/modes/ - system default modes for Sway (keybindings)
    /etc/sway/outputs/ - system default settings for output configuration
    /etc/sway/inputs/ - system default settings for input devices
    /etc/sway/variables - system default variables for default apps and settings

    /usr/share/sway/scripts/ - scripts for weather inficator, WOB indicator, etc.
    /usr/share/sway/themes/ - theme and color settings

## Change keyboard layout

By default, sway starts with the US QWERTY keymap. Edit `/etc/sway/inputs/default-keyboard.conf`: to add, e.g, Russian layout, change "`xkb_layout us`" to "`xkb_layout us,ru`". To define keyboard layout switch method, add "`xkb_options grp:caps_toggle`", which will allow you to switch the layout with a CapsLock (more options can found here: [xkeyboard-config.7](http://manpages.ubuntu.com/manpages/bionic/man7/xkeyboard-config.7.html) and [sway-input.5](http://manpages.ubuntu.com/manpages/jammy/man5/sway-input.5.html))

Example:

    input type:keyboard {
       xkb_layout us,ru
       xkb_options grp:caps_toggle
    }