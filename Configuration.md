## Configuring multi-monitor setups
The easiest way to do so is to use ArandR GUI tool that is pre-installed. Note that ArandR settings are session-wide, to keep it after reboot, use `Save As` button in the ArandR, then make this .sh script executable and add the following line into your .xinitrc: `bash /path/to/arandr/script`.

**Note:** if your setup includes different monitor resolutions and you want to use them as monitors with equal software resolution, the bug-free way to do so is `--scale` option for the xrandr command. Refer to xrandr manual for details.

## Change default cursor theme/size
Just edit your `.xinitrc` file: by default there's an entry like `xsetroot -cursor_name left_ptr`, that entry only sets default cursor type, not the theme nor size. You can use `xsetroot -xcf /path/to/cursor <size>` to set any custom cursor as default.

**Note:** sometimes on setups with different monitor resolution cursor size may be displayed incorrectly. To fix this replace that `xsetroot` line with `xsetroot -xcf /usr/share/icons/Adwaita/cursors/left_ptr 16`.

