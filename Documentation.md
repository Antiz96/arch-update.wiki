## SYNOPSIS
arch-update [OPTION]

## DESCRIPTION
A (.desktop) clickeable icon that automatically changes to act as a pacman update notifier/applier, easy to integrate with any DE/WM, docks, launch bars or app menus.
<br>
Optionnal support for the AUR (through [yay](https://aur.archlinux.org/packages/yay) or [paru](https://aur.archlinux.org/packages/paru)) and desktop notifications.

## OPTIONS
If no option is passed, perform the main update function : Check for available updates and print the list of packages available for update, then ask for the user's confirmation to proceed with the installation (**pacman -Syu**).
<br>
It also supports AUR packages if [yay](https://aur.archlinux.org/packages/yay) or [paru](https://aur.archlinux.org/packages/paru) is installed.
<br>
The update function is launched when you click on the (.desktop) icon.

### -c, --check
Check for available updates and change the (.desktop) icon if there are.
<br>
It sends a desktop notification if [libnotify](https://archlinux.org/packages/extra/x86_64/libnotify/) is installed.
<br>
It supports AUR updates if [yay](https://aur.archlinux.org/packages/yay) or [paru](https://aur.archlinux.org/packages/paru) is installed.
<br>
The **--check** option is automatically launched at boot and then every hour if you enabled the **systemd.timer** with the following command :
<br>
```
systemctl --user enable --now arch-update.timer
```

### -v, --version
Print the current version.

### -h, --help
Print the help

## EXIT STATUS
### 0      
if OK

### 1      
if problems (user didn't gave confirmation to proceed with the installation, a problem happened during the update process, the user passed an invalid option, ...)