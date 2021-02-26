- [Running As Service on Pi3](#running-as-service-on-pi3)

## Running As Service on Pi3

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