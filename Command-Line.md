1. [Command Line Options](#Command-Line-Options)
2. [Data Files](#Data-Files)

## Command Line Options
While the configuration of picture_frame is done in a separate config file ('configuration.yaml'), there are still some command line options you might need to get started.  

Exactly how you do this will depend if you did a 'PIP install' or using the sources.

For example, with 'PIP install' you can run `picture_frame` from anywhere on the console, because a starter scipt is installedd unter `~/.local/bin/picture_frame` To get a short help for the command line options just type:

````shell
picture_frame -h
````

Using the sources you have to do this:

````shell
cd /path/to/my/sources/picture_frame
python3 -m picframe.picture_frame -h
````

---

You can see all possible options your version supports by starting picture_frame with the -h option.

Short  | Long Name | Command | Example  
--- | --- | ---  | ---
`-h` | `--help` | shows all command line options |
`-v` | `--version` | print version info of picture_frame and its required packages  |`picture_frame -v`<br>picture_frame version:  1.0.0<br><br>Checking required packages......<br>PIL :  7.2.0<br>exifread :  2.3.2<br>pi3d :  2.42<br>aml :  5.3.1<br>paho.mqtt :  1.5.1<br>iptcinfo3 :  2.1.4<br>numpy :  1.19.5<br>ninepatch : installed, but no version info<br><br>Checking optional packages......<br>pyheif :  0.5.1
`-i DESTINATION_DIRECTORY` | `--initialize DESTINATION_DIRECTORY`|              creates standard file structure for picture_frame in destination directory | `picture_frame -i .`<br>creates the folder `picture_frame` which contains the required data files
configfile | | `configuration.yaml` which contains all the configuration for `picture_frame` | `picture_frame ~/picture_frame/config/configuration.yaml`

## Data Files

The data files folder `picture_frame`contains all the required data

Folder | Content | Description
--- | --- | ---
`config` | `configuration_example.yaml` | Copy this file as `configuration.yaml` and configure it to your needs. This is needed to start `picture_frame`.
`html` | Html code | html content to control `picture_frame` over a simple browser interface.
`data` | data files like fonts, shaders, mats, 'no image' image | If you are adventurous, you can modify these files. But be warned, `picture_frame` may no longer work properly.

---
**NOTE**

If you are running `picture_frame` from source you don't have to run the `-i` option necessarily. But ensure, that your `configuration.yaml` entries point to the corresponded folders in your source code structure.
---
