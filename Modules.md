## Module predefined attributes
**`__name__`**

It is  a name of a module. It gets its value depending on how we execute the containing script.
When you run your script, the `__name__` variable equals `__main__`. When you import the containing script, it will contain the name of the script.
```python
# module1.py
print("__name__ = " + __name__)
```
```python
# module2.py
import module1
```
Run `module1.py` as a script:
```
$ python module1.py 
__name__ = __main__
```
Import `module1.py` from the `module2.py`:
```
$ python module2.py
__name__ = module1
```
Use the next code as an entry point when executing module as a script.
```python
if __name__ == '__main__':
    main()
```

**`__file__`**

It is the pathname of the file from which the module was loaded, if it was loaded from a file. The `__file__` attribute may be missing for certain types of modules, such as C modules that are statically linked into the interpreter; for extension modules loaded dynamically from a shared library, it is the pathname of the shared library file.
```python
# module1.py
import os
print("__file__ = " + __file__)
# Print current working directory
print("cwd = " + os.getcwd())
# Extract filename from the filepath
print("basename = " + os.path.basename(__file__))
```
```python
# module2.py
import module1
```
Run `module1.py` as a script. Then the `__file__` variable will contain the filepath relative to the current working directory.
```
python module1.py
__file__ = module1.py
cwd = /home/<user>/Workspace
basename = module1.py
```
Import `module1.py` from the `module2.py`. Then the `__file__` variable will contain the absolute file path.
```
$ python module2.py
__file__ = /home/<user>/Workspace/module1.py
cwd = /home/<user>/Workspace
basename = module1.py
```

**`module.__dict__`**

Special read-only attribute. It is the module’s namespace as a dictionary object.
```python
# module1.py
x = 2
l = ["a", "b"]
```
```python
# module2.py
import module1
print("module1.x = {}".format(module1.__dict__["x"]))
print("module1.l = {}".format(module1.__dict__["l"]))
print("module1.__name__ = {}".format(module1.__dict__["__name__"]))
```
Import `module1.py` from the `module2.py`.
```
$ python module2.py
module1.x = 2
module1.l = ['a', 'b']
module1.__name__ = module1
```
## Getting project structure root directory using `__file__`.

```
ROOT_DIR = os.path.dirname(os.path.abspath(__file__)) # This is your Project Root
```
or 

```
ROOT_DIR = os.path.dirname(os.path.realpath(__file__)) # This is your Project Root
```
or
```
from pathlib import Path

def get_project_root() -> Path:
    """Returns project root folder."""
    return Path(__file__).parent.parent
```

## References
1. [Data model](https://docs.python.org/3/reference/datamodel.html#index-43)
2. [The import system](https://docs.python.org/3/reference/import.html#__name__)