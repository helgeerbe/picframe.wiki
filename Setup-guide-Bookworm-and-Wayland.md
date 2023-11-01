# Download Imager and OS
Download imager (to create sd card) and an image of the Raspberry Pi OS with desktop (64 bit).
- [Imager](https://www.raspberrypi.com/software/)
- [Raspberry OS](https://www.raspberrypi.com/software/operating-systems/)

> [!NOTE]
> At the time of writing, this was the actual image.<br>  
> Raspberry Pi OS with desktop<br> 
> Release date: October 10th 2023<br> 
> System: 64-bit<br> 
> Kernel version: 6.1<br>
> Debian version: 12 (bookworm)<br> 
> Size: 1,093MB<br> 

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

Login via ssh to your raspberry and do an OS update:
````sh
ssh pi@raspberrypi
sudo apt-get update 
sudo apt-get full-upgrade 
sudo reboot 
````

After reboot login via ssh to your raspberry and run `raspi-config` for some initial settings:
````sh
ssh pi@raspberrypi
sudo raspi-config
````

This should show config tool

![image](https://github.com/helgeerbe/picframe/assets/59169507/bedb6607-e756-41bf-806f-570aa90fa692)

2 Display Option -> D2 Screen Blanking -> Disable Screen Blanking
5 Localisation Options -> L1 Locale -> de_DE.UTF-8 UTF-8 (or whatever what your country is)
6 Advanced Options -> A1 Expand Filesystem and reboot

When you are done, click 'Finish' and confirm that you want to reboot.

![image](https://github.com/helgeerbe/picframe/assets/59169507/cd5b57e1-a5da-4734-843c-435cfdd5586b)







