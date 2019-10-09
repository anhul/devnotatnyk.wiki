## Module `venv`
The `venv` module provides support for creating lightweight “virtual environments” with their own site directories, optionally isolated from system site directories. Each virtual environment has its own Python binary (which matches the version of the binary that was used to create this environment) and can have its own independent set of installed Python packages in its site directories.
### Linux setup
Enter the directory of project for which the virtual environment to be created. 
Create virtual environment.
```
$python3.7 -m venv myvenv
```
Enter newly created virtual environment and list files and directories.
```
$cd myvenv
$ ls -gG
total 20
drwxr-xr-x 2 4096 жов 10 01:14 bin
drwxr-xr-x 2 4096 жов 10 01:14 include
drwxr-xr-x 3 4096 жов 10 01:14 lib
lrwxrwxrwx 1    3 жов 10 01:14 lib64 -> lib
-rw-r--r-- 1   69 жов 10 01:14 pyvenv.cfg
drwxr-xr-x 3 4096 жов 10 01:14 share

```
List files in `bin` directory.
```
$cd bin
$ ls -gG
total 32
-rw-r--r-- 1 2219 жов 10 01:14 activate
-rw-r--r-- 1 1275 жов 10 01:14 activate.csh
-rw-r--r-- 1 2427 жов 10 01:14 activate.fish
-rwxr-xr-x 1  271 жов 10 01:14 easy_install
-rwxr-xr-x 1  271 жов 10 01:14 easy_install-3.7
-rwxr-xr-x 1  243 жов 10 01:14 pip
-rwxr-xr-x 1  243 жов 10 01:14 pip3
-rwxr-xr-x 1  243 жов 10 01:14 pip3.7
lrwxrwxrwx 1    9 жов 10 01:14 python -> python3.7
lrwxrwxrwx 1    9 жов 10 01:14 python3 -> python3.7
lrwxrwxrwx 1   18 жов 10 01:14 python3.7 -> /usr/bin/python3.7

```
Activate virtual environment
```
$ source activate
(myvenv) <user>:~/Workspace/venv_proj/myvenv/bin$
```
List preinstalled packages.
```
$ pip list --format=columns
Package       Version
------------- -------
pip           9.0.1  
pkg-resources 0.0.0  
setuptools    39.0.1 
```
Deactivate virtual environment.
```
$deactivate
```
Install required packages.
```
$pip3.7 install requests
```
Create `requirements.txt` file.
```
$ pip3 freeze > requirements.txt
$ cat requirements.txt 
beautifulsoup4==4.8.1
bs4==0.0.1
certifi==2019.9.11
chardet==3.0.4
idna==2.8
pkg-resources==0.0.0
requests==2.22.0
soupsieve==1.9.4
urllib3==1.25.6
```
You can then install all packages from the `requirements.txt` when setup new virtual environment.
```
$ pip3.7 install -r requirements.txt
```
