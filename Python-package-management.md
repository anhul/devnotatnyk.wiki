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

## Python modules location
### Where Python modules can be located.

When you import a module, you usually can check the __file__ attribute of the module to see where the module is in your filesystem:
```
>>> import numpy
>>> numpy.__file__
'/usr/local/lib/python2.7/dist-packages/numpy/__init__.pyc'
```

### How Python finds installed modules.

Use `sys.path` to list directories where Python looks into to search for the modules or packages.
`sys.path` is populated using the current working directory (or directory containing the script that was used to invoke the Python interpreter), followed by directories listed in your `PYTHONPATH` environment variable, followed by installation-dependent default paths, which are controlled by the `site` module.
```
>>> import sys
>>> print(sys.path)
['', '/usr/local/lib/python36.zip', '/usr/local/lib/python3.6', '/usr/local/lib/python3.6/lib-dynload', '/usr/local/lib/python3.6/site-packages']
```
or for better readability
```
>>> print("\n".join(sys.path))

/usr/local/lib/python36.zip
/usr/local/lib/python3.6
/usr/local/lib/python3.6/lib-dynload
/usr/local/lib/python3.6/site-packages
```
**sys.path[0]**

`sys.path[0]` is the directory containing the s>cript that was used to invoke the Python interpreter. If the script directory is not available (e.g. if the interpreter is invoked interactively or if the script is read from standard input), `sys.path[0]` is the empty string, which directs Python to search modules in the current directory first.

E.g.: Python interpreter is invoked by the script in `/home/user/app1` folder
```
$ pwd
/home/user/app1
$ cat test.py 
import sys
print(sys.path)
$ python3 test.py
['/home/user/app1', '/usr/local/lib/python36.zip', '/usr/local/lib/python3.6', '/usr/local/lib/python3.6/lib-dynload', '/usr/local/lib/python3.6/site-packages']
```
**Environment variable PYTHONPATH**

`PYTHONPATH` is an environment variable which you can set to add additional directories where python will look for modules and packages. 
Directories set in `PYTHONPATH` are added to `sys.path` just after `sys.path[0]`.
```
$ export PYTHONPATH=~/Dropbox
$ PYTHONPATH=$PYTHONPATH:~/Workspace
$ env | grep PYTHONPATH
PYTHONPATH=/home/user/Dropbox:/home/user/Workspace
$ python3
Python 3.6.3 (default, Nov  8 2017, 00:22:02) 
>>> import sys
>>> sys.path
['', '/home/user/Dropbox', '/home/user/Workspace', '/usr/local/lib/python36.zip', '/usr/local/lib/python3.6', '/usr/local/lib/python3.6/lib-dynload', '/usr/local/lib/python3.6/site-packages']
>>> 
```
To make `PYTHONPATH` permanent, set the variable in your shell's init file (usually ~/.bashrc):
```
export PYTHONPATH=$PYTHONPATH:~/Workspace
```

**Modify sys.path during Python session**
```
sys.path.append("/some/path")
```

## References
1.[How does python find packages?](https://leemendelowitz.github.io/blog/how-does-python-find-packages.html)
