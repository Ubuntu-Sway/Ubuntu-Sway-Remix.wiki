### How can I change the Waybar panel settings?

You can copy default config files from `/etc/xdg/xdg-ubuntusway/waybar/` to `~/.config/waybar` and edit them to your liking. If you want to extend the default config, rename `~/.config/waybar/config.jsonrc.example` and `~/.config/waybar/style.css.example` to `config.jsonrc` and `style.css` respectively and edit it by adding new modules (don't remove `include` lines)

### How to disable shortcut hint panel (nwg-wrapper)?

Comment (or remove) the line `'[ -x "$(command -v nwg-wrapper)" ] && [ -f $HOME/.config/nwg-wrapper/help.sh ] && /usr/share/sway/scripts/help.sh'` in `/etc/sway/config.d/99-autostart-applications.conf`

### Screen is corrupted after return from sleep or hibernate mode

Try to add `WLR_DRM_NO_MODIFIERS=1` in `/etc/profile.d/sway.sh`

### How to disable automatic screen lock?

Click on the "eye" button on the Waybar panel

### How to adjust idle time?

Edit `/etc/sway/variables`, go to the "Idle configuration" and edit "*_timeout" to your liking (values in seconds)

### After starting USR in Virtual Machine I get a login prompt. What is default login/password?

For running USR in VM you need to enable 3D hardware acceleration. [See](https://github.com/Ubuntu-Sway/Ubuntu-Sway-Remix/wiki/Virtualization). After this, USR should boot into Sway desktop.