## Pip

pip is a package-management system used to install and manage software packages written in Python. Many packages can be found in the default source for packages and their dependencies — Python Package Index (PyPI).
pip is a recursive acronym for "Pip Installs Packages".

### Installing pip
**Ubuntu, Python 3** 
```
sudo apt update
```
```
sudo apt install python3-pip
```
```
which pip3
or
pip3 -v

```
### Main commands
Show help for commands.
```
pip3 help
```
Show help for the specific command.
```
pip3 help <command>
```
Search PyPI for packages.
```
pip3 search <package>
pip3 search wxPython
```
Install the package.
```
sudo pip3 install <package>
sudo pip3 install pydocstyle 
```
Uninstall the package.
```
sudo pip3 uninstall <package>
sudo pip3 uninstall pydocstyle 
```
Update installed package.
```
sudo pip3 install -U <package>
sudo pip3 install -U beautifulsoup4
```
Save the list of installed packages and their versions into the file.
```
pip3 freeze > requirements.txt
```
Install packages listed in the file.
```
pip3 install -r requirements.txt
```