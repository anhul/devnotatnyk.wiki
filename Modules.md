## Module predefined attributes
**`__name__`**

It is  a name of a module. It gets its value depending on how we execute the containing script.
When you run your script, the `__name__` variable equals `__main__`. When you import the containing script, it will contain the name of the script.
```python
# module1.py
print(__name__)
```
```python
# module2.py
import module1
```
Run `module1.py` as a script:
```
$ python module1.py 
__main__
```
Import `module1.py` from the `module2.py`:
```
$ python module2.py
module1
```
Use the next code as an entry point when executing module as a script.
```python
if __name__ == '__main__':
    main()
```

**`__file__`**

**`__dict__`**

## References
1. [Data model](https://docs.python.org/3/reference/datamodel.html#index-43)
2. [The import system](https://docs.python.org/3/reference/import.html#__name__)