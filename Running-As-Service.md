- [Running From Command Line on Pi3](#running-from-command-line-on-pi3)
- [Running As Service on Pi3](#running-as-service-on-pi3)
- [Running From Command Line on Pi3](#running-from-command-line-on-pi4)
- [Running As Service on Pi4 Console only](#running-as-service-on-pi4)

## Running From Command Line on Pi3

Assuming you ran the install operation to create `picframe_data/` in your home directory: 

```shell
picframe ~/picframe_data/config/configuration.yaml
```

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

## Running From Command Line on Pi4

From the desktop with attached keyboard this will be the same as for the Pi3.
However over ssh or without the desktop (which will need to be turned off when
starting automatically i.e. set boot to command line) it is required to start X (the windows system) and, for the moment, that needs to be done by root to enable the correct
graphics drivers:

```shell
sudo xinit /usr/bin/python3 /home/pi/picframe_data/run_start.py /home/pi/picframe_data/config/configuration.yaml
```

## Running As Service on Pi4

```shell
sudo nano /etc/systemd/system/picframe.service
```

```init
[Unit]
Description=Pi3D on Pi4
After=multi-user.target

[Service]
Type=idle

User=root
ExecStart=xinit /usr/bin/python3 /home/pi/picframe/run_start.py /home/pi/picframe_dat$

#Restart=always

[Install]
WantedBy=multi-user.target
```

## Controlling the service

You have the following options:

- Enable service `systemctl --user enable picframe.service`
- Disable service `systemctl --user disable picframe.servcie`
- Start service `systemctl --user start picframe.service`
- Stop service `systemctl --user stop picframe.service`
- Stop restart `systemctl --user restart picframe.service`
- Check logfiles `journalctl --user-unit picframe.service`

For Pi 4 the service needs to be controlled by root `sudo systemctl enable picframe.service` etc

This works for autlogin to console or GUI.

If you want to start **PictureFrame** without autologin use
`loginctl enable-linger pi`. Assuming 'pi' is your username. To disable it run `loginctl disable-linger pi`