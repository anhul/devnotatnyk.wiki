### sys.executable
A string giving the absolute path of the executable binary for the Python interpreter, on systems where this makes sense. If Python is unable to retrieve the real path to its executable, `sys.executable` will be an empty string or None.
```python
# Windows system python executable
>>> sys.executable
'C:\\Users\\<user>\\AppData\\Local\\Programs\\Python\\Python37\\pythonw.exe'

# Windows virtual environment python executable
>>> sys.executable
'C:\\Users\\<user>\\<project>\\venv3\\Scripts\\python.exe'

# Linux system python executable
>>> sys.executable
'/usr/bin/python'
```
### sys.platform
This string contains a platform identifier that can be used to append platform-specific components to `sys.path`, for instance.
```python
#Windows
>>> sys.platform
'win32'

#Unix SunOS
>>> sys.platform
'sunos5'

#Linux
>>> sys.platform
'linux2'
```