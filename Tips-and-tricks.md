## AUR Support
Arch-Update supports AUR packages when checking and installing updates if **yay** is installed
<br>
See https://github.com/Jguer/yay and https://aur.archlinux.org/packages/yay

## Desktop notifications Support
Arch-Update supports desktop notifications when performing the **--check** function if **libnotify (notify-send)** is installed
<br>
See https://wiki.archlinux.org/title/Desktop_notifications

## Modify the auto-check cycle
If you enabled the systemd.timer, the **--check** option is launched automatically at boot and then every hour
<br>
If you want to change that cycle, you can edit the **/usr/lib/systemd/user/arch-update.timer** file and modify the **OnUnitActiveSec** value
<br>
The timer needs to be re-enabled to apply changes, you can do so by typing the following command :
<br>
**systemctl --user enable --now arch-update.timer**
<br>
See https://www.freedesktop.org/software/systemd/man/systemd.time.html

## Show packages version changes
If you want Arch-Update to show the packages version changes in the main **update** function, you can edit the **/usr/bin/arch-update** file (with root privileges) and delete the following part from the **PACKAGES** and **AURPACKAGES** variables at **line 15 and 19** :
<br>
| awk '{print $1}'
<br>
So they respectively look like this :
<br>
**PACKAGES=$(checkupdates)**
<br>
**AURPACKAGES=$(yay -Qua)**