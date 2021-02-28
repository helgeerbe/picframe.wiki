- [Sources or PIP Install?](#sources-or-pip-install)
  - [PIP Install the Easy Way](#pip-install-the-easy-way)
    - [When](#when)
    - [How](#how)
  - [Sources for Developers](#sources-for-developers)
    - [When](#when-1)
    - [How](#how-1)
  
## Sources or PIP Install?

### PIP Install the Easy Way

#### When

#### How

```shell
python3 -m pip install picframe
```
If you see something like:

```shell
"The script picframe is installed in '/home/pi/.local/bin' which is not on PATH."
```
Reboot: `sudo reboot`

### Sources for Developers

#### When

#### How

The following commands will download the sources and install picframe in 'editable' mode. That  means anny changes to the code will have immediate effect.

```shell
git clone https://github.com/helgeerbe/picframe.git
cd picframe
python3 -m pip install -e .
```
