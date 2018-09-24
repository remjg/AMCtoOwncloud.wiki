Various improvements:
* pathlib instead of os.path
* add an install.sh script to easier installation and configuration

Refactoring:
* create a module separated from the nautilus script

New features:
* shorten links using [pyshorteners](https://github.com/ellisonleao/pyshorteners)
* add *Dolphin* (KDE file manager) integration via a custom *Service Menu*
* add *Thunar (*XFCE* file manager) integration via a *Custom Action*
* send emails to users providing the share link
* add a gtk interface