An example where there is an attempt to read file which does not exist.
```python
with open("testfile.txt") as tf:
    lines = tf.readlines()
print("Proceed execution after 'with open'")
```
As a result the FileNotFoundError exception is raised and the program execution is finished.
```shell
Traceback (most recent call last):
  File "/home/andriy/Workspace/test.py", line 1, in <module>
    with open("testfile.txt") as tf:
FileNotFoundError: [Errno 2] No such file or directory: 'testfile.txt'

Process finished with exit code 1

```
## References
1. [Exception and Error Handling in Python](https://www.datacamp.com/community/tutorials/exception-handling-python)
2. [Built-in Exceptions](https://docs.python.org/3/library/exceptions.html)