## AUR Support
Arch-Update supports AUR packages when checking and installing updates if **yay** or **paru** is installed
<br>
See https://github.com/Jguer/yay and https://aur.archlinux.org/packages/yay
<br>
See https://github.com/morganamilo/paru and https://aur.archlinux.org/packages/paru

## Desktop notifications Support
Arch-Update supports desktop notifications when performing the **--check** function if **libnotify (notify-send)** is installed
<br>
See https://wiki.archlinux.org/title/Desktop_notifications

## Modify the auto-check cycle
If you enabled the systemd.timer, the **--check** option is launched automatically at boot and then every hour.
<br>
<br>
If you want to change that cycle, you can edit the **/usr/lib/systemd/user/arch-update.timer** file (*or **/etc/systemd/user/arch-update.timer** if you installed arch-update from source*) and modify the **OnUnitActiveSec** value
<br>
The timer needs to be re-enabled to apply changes, you can do so by typing the following command :
<br>
```
systemctl --user enable --now arch-update.timer
```
<br>
See https://www.freedesktop.org/software/systemd/man/systemd.time.html

## Show packages version changes
If you want Arch-Update to show the packages version changes in the main **update** function, launch the following command : 
<br>
```
sudo sed -i "s/ | awk '{print \$1}'//g" /usr/bin/arch-update
```