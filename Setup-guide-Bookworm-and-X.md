# Download Imager and OS
Download imager (to create sd card) and an image of the Raspberry Pi OS lite (64 bit).
- [Imager](https://www.raspberrypi.com/software/)
- [Raspberry OS](https://www.raspberrypi.com/software/operating-systems/)

> [!NOTE]
> At the time of writing, this was the actual image.<br>  
> Raspberry Pi OS Lite<br>
> Release date: October 10th 2023<br>
> System: 64-bit<br>
> Kernel version: 6.1<br>
> Debian version: 12 (bookworm)<br>
> Size: 435MB<br>

# Preparing sd card

![image](https://github.com/helgeerbe/picframe/assets/59169507/160289dc-e6ad-4cef-aebb-4aed49d0c3ac)
1. The raspberry device (in my case a Pi 3)
2. Own image and then select the downloaded image
3. Your sd card

Click 'NEXT' and enter your settings (yellow frame).

![image](https://github.com/helgeerbe/picframe/assets/59169507/66b87523-c585-42a1-8155-706726a3fab6)

![image](https://github.com/helgeerbe/picframe/assets/59169507/3680dcae-84de-4ca8-8aae-90be077b5d2d)
![image](https://github.com/helgeerbe/picframe/assets/59169507/9f6d0210-a39e-43b9-8847-236f544422e4)

I will use those settings throughout this guide

Click 'SAVE' and confirm your settings (yellow frame).

![image](https://github.com/helgeerbe/picframe/assets/59169507/8e5271a8-4865-4c7d-933e-bf821d529a55)

Confirm that you want to delete the actual data on your sd card (yellow frame)

![image](https://github.com/helgeerbe/picframe/assets/59169507/8faf6871-a0e8-4a7f-aefd-dd04d9035fc6)

Done

![image](https://github.com/helgeerbe/picframe/assets/59169507/e2aef839-2f9c-4b4e-bcc0-e3177bb770f2)

# Initial setup of your raspberry

Remove sd card and put it into your raspberry. Power on the device.

Raspberry should boot to desktop.

Login via ssh to your raspberry and do an OS update and install missing software packages:
````sh
ssh pi@raspberrypi
sudo apt-get update 
sudo apt-get full-upgrade
sudo apt-get install --no-install-recommends   xserver-xorg   xserver-xorg-legacy   xinit   python3-pip   libopenjp2-7   libgles-dev   libatlas3-base   libxrender-dev python3-venv
sudo reboot 
````
After reboot login via ssh to your raspberry and configure Xorg
In order to run PictureFrame, configure the X server to execute as root.
```sh
ssh pi@raspberrypi
sudo sed -i 's/\(^allowed_users=\).*/\1anybody/' /etc/X11/Xwrapper.config
sudo bash -c 'echo "needs_root_rights=yes" >> /etc/X11/Xwrapper.config'
```

Run `raspi-config` for some initial settings:
````sh
sudo raspi-config
````

This should show config tool

![image](https://github.com/helgeerbe/picframe/assets/59169507/bedb6607-e756-41bf-806f-570aa90fa692)

- 1 System Options -> S5 Boot -> B2 Console Autologin as 'pi' user
- 2 Display Options -> D2 Screen Blanking -> Disable screen blanking
- 5 Localisation Options -> L1 Locale -> de_DE.UTF-8 UTF-8 (or whatever what your country is)
- 6 Advanced Options -> A1 Expand Filesystem and reboot

When you are done, click 'Finish' and confirm that you want to reboot.

![image](https://github.com/helgeerbe/picframe/assets/59169507/cd5b57e1-a5da-4734-843c-435cfdd5586b)

# Install picframe

picframe will run under the user 'pi' with restricted rights. And we will setup a virtual python environment, so picframe dependencies will not interfere with other python applications that you might use as well.

## Create python virtual environment and activate it

````sh
ssh pi@raspberrypi
mkdir venv_picframe
python -m venv /home/pi/venv_picframe
source venv_picframe/bin/activate
````

## Install picframe

Install picframe

````sh
pip install picframe
````

At the end you should see something like this

````sh
Installing collected packages: paho-mqtt, IPTCInfo3, PyYAML, Pillow, numpy, defusedxml, pi3d, pi-heif, ninepatch, picframe
Successfully installed IPTCInfo3-2.1.4 Pillow-9.5.0 PyYAML-6.0.1 defusedxml-0.7.1 ninepatch-0.2.0 numpy-1.26.1 paho-mqtt-1.6.1 pi-heif-0.13.1 pi3d-2.49 picframe-2023.7.26.post1
````

## Configure picframe

````sh
picframe -i /home/pi/ # accept defaults
mkdir {Pictures,DeletedPictures}
````

Set config to use glx
````sh
nano ~/picframe_data/config/configuration.yaml
# use_glx: True
````

Create autostart script for wayfire (compositor for wayland)

````sh
nano start_picframe.sh
#copy content from below in editor
chmod +x ./start_picframe.sh
````

Content of file is:

````sh
#!/bin/bash
wlr-randr --output HDMI-A-1 --off
export SDL_VIDEODRIVER=wayland # sdl has to use wayland
source /home/pi/venv_picframe/bin/activate # activate phyton virtual env
picframe &  #start picframe
wlr-randr --output HDMI-A-1 --on
````

# Autostart picframe

Programs that sould be autostarted by wayfire have to be configured in `~/.config/wayfire.ini`
At the moment I don't know why this isn't working, if you boot to desktop with user 'pi' logged in. Therefore we boot to console with user 'pi' logged in and use a systemd service to start 'wayfire'. 

Create `wayfire.ini`

````sh
nano ~/.config/wayfire.ini
#copy content from below
````

Content of `wayfire.ini`

````ini
[core]
plugins = autostart
xwayland = false

[autostart]
picframe = /home/pi/start_picframe.sh
````

Create user systemd service to start picframe on boot

````bash
mkdir ~/.config/systemd/user/ -p
nano ~/.config/systemd/user/picframe.service
# copy text from below in editor
````

```ÌNI
[Unit]
Description=PictureFrame on Pi3

[Service]
ExecStart=/usr/bin/wayfire
Restart=always

[Install]
WantedBy=default.target
````

Enable service and reboot

````sh
systemctl --user enable picframe.service
sudo reboot
````

Enjoy the show !!!!


***


Controlling the service

You have the following options:

- Enable service `systemctl --user enable picframe.service`
- Disable service `systemctl --user disable picframe.servcie`
- Start service `systemctl --user start picframe.service` (does not work over ssh)
- Stop service `systemctl --user stop picframe.service`
- Stop restart `systemctl --user restart picframe.service` (does not work over ssh)
- Check logfiles `journalctl --user-unit picframe.service`

# Additional tweaks

## Disable bluetooth

To disable bluetooth

`sudo nano /boot/config.txt`

Look for

```ìni
# Additional overlays and parameters are documented
# /boot/firmware/overlays/README
````

and add below:

For pi prior 5
```ìni
# Disable Bluetooth
dtoverlay=disable-bt
````

For pi 5
```ìni
# Disable Bluetooth
dtoverlay=disable-bt-pi5
````


## Silent boot

To minimize the output on screen while the raspi boot up

`sudo nano /boot/cmdline.txt`

Append to the line

````txt
quiet logo.nologo loglevel=3 vt.global_cursor_default=0
````






