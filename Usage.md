## The (.desktop) icon
The (.desktop) icon is located in **/usr/share/applications/arch-update.desktop**.
<br>
It will automatically change depending on different states (cheking for updates, updates available, installing updates, up to date).
<br> 
It will launch the main **update** function when clicked. It is easy to integrate with any DE/WM, docks, launch bars or app menus.

## The systemd service and timer
There is a systemd service in **/usr/lib/systemd/user/arch-update.service** (*or in **/etc/systemd/user/arch-update.service** if you installed arch-update from source*) that launches the **--check** function.
<br>
<br>
There's  also  a  systemd timer in **/usr/lib/systemd/user/arch-update.timer** (*or in **/etc/systemd/user/arch-update.timer** if you installed arch-update from source*) that automatically launches the systemd service at boot and then every hour.
<br>
<br> 
In order to make the systemd timer work, you need to enable it with the following command :
<br>
```
systemctl --user enable --now arch-update.timer
```