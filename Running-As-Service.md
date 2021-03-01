- [Running As Service on Pi3](#running-as-service-on-pi3)
- [Running As Service on Pi4 Console only](#running-as-service-on-pi4-console-only)

## Running As Service on Pi3 (Console or GUI)

The example shows how to run **PictureFrame** as systemd user service on a pi3.


Create `~/.config/systemd/user/picframe.service`
```init
[Unit]
Description=PictureFrame on Pi3

[Service]
ExecStart=/home/pi/.local/bin/picframe ~/picframe/config/configuration.yaml
Restart=always

[Install]
WantedBy=default.target
```

## Running As Service on Pi4 Console only

The example shows how to run **PictureFrame** as systemd user service on a pi4 without GUI.

On pi4 it is required to start X (the windows system). To start X as user pi on startup you need to install: 
`apt-get install xserver-xorg-legacy` 

Edit this file:
`sudo nano /etc/X11/Xwrapper.config`

````shell
allowed_users=anybody
needs_root_rights=yes
````

This allows anybody to start X who can get root privileges ( like right to do `sudo`)



Create `~/.config/systemd/user/picframe.service`
```init
[Unit]
Description=PictureFrame on Pi4

[Service]
ExecStart=xinit /home/pi/.local/bin/picframe /home/pi/picframe_data/config/configuration.yaml -- -s off -dpms -s noblank
Restart=always

[Install]
WantedBy=default.target
```


## Controlling the service

You have the following options:

- Enable service 'systemctl --user enable picframe.service'
- Disable service 'systemctl --user disable picframe.servcie'
- Start service `systemctl --user start picframe.service`
- Stop service `systemctl --user stop picframe.service`
- Stop restart `systemctl --user restart picframe.service`
- Check logfiles `journalctl --user-unit picframe.service`
  
This works for autlogin to console or GUI.

If you want to start **PictureFrame** without autologin use
`loginctl enable-linger pi`. Assuming 'pi' is your username. To disable it run `loginctl disable-linger pi`