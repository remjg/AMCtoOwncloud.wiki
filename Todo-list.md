Bug:
* If `replace_csv=True`, semi-colons `:` are added at the end of lines each time the script is executed

Various improvements:
* pathlib instead of os.path

Refactoring:
* create a module separated from the nautilus script

New features: 
* shorten links
* write a LaTeX file that extract students name and links and write a letter for each student
* add *Dolphin* (KDE file manager) integration via a custom *Service Menu*