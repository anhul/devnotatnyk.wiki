## Catching and handling exceptions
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
### The `try-except` block

The `try` and `except` block in Python is used to catch and handle exceptions. 
- In the `try` clause, all statements are executed until an exception is encountered.
- `except` is used to catch and handle the exception(s) that are encountered in the try clause.

Basic example of exception handling without indication which exception is supposed to be handled.
```python
try:
    with open("testfile.txt") as tf:
        lines = tf.readlines()
except:
    print("Some error has happened. Not clear which one")
print("Proceed execution")
```
It is not recommended to handle exceptions is this way since we do not know what actually has happened.
All exceptions are caught in this case.
```shell
Some error has happened
Proceed execution

Process finished with exit code 0

```
Similar but with explicit indication that we are catching all exception belonging to the Exception class which is parent class for almost all exceptions.
```python
try:
    with open("testfile.txt") as tf:
        lines = tf.readlines()
except Exception as error:
    print(error)

print("Proceed execution")
```
```shell
[Errno 2] No such file or directory: 'testfile.txt'
Proceed execution
```
The best way is to use exception which is expected in each specific case.
```python
try:
    with open("testfile.txt") as tf:
        lines = tf.readlines()
except FileNotFoundError:
    print("Specified file was not found")
    print("Do something")

print("Proceed execution")
```
Several exceptions are allowed either.
```python
try:
    with open("testfile.txt") as tf:
        lines = tf.readlines()
except FileNotFoundError:
    print("Specified file was not found")
except PermissionError:
    print("Check permission to read file")

print("Proceed execution")
```
### The `try-except-else` block
Using the `else` statement, you can instruct a program to execute a certain block of code only in the absence of exceptions.
```python
try:
    with open("testfile.txt") as tf:
        lines = tf.readlines()
    print("try block successfully finished")
except FileNotFoundError:
    print("Specified file was not found")
else:
    print("No exceptions. Add some code here ")

print("Proceed execution")
```

```shell
try block successfully finished
No exceptions. Add some code here 
Proceed execution
```
### The `try-except-[else-]finally` block
`finally` enables you to execute sections of code that should always run, with or without any previously encountered exceptions. May be useful to implement some sort of action to clean up after executing your code.

```python
import sys
try:
    with open("testfile.txt") as tf:
        lines = tf.readlines()
    print("try block successfully finished")
    sys.exit()
except FileNotFoundError:
    print("Specified file was not found")
    sys.exit()
else:
    print("No exceptions. Add some code here ")
finally:
    print("Perform some clean up here")
```
**With exception**
```shell
Specified file was not found
Perform some clean up here
```
**Without exception**
```shell
try block successfully finished
Perform some clean up here
```

## Raising exceptions

We can use `raise` to throw an exception if a condition occurs. The statement can be complemented with a custom exception.
```python
x = -2
if x < 0:
    raise ValueError("Only possitive values are supported")
```
```shell
Traceback (most recent call last):
  File "/home/andriy/Workspace/test.py", line 3, in <module>
    raise ValueError("Only possitive values are supported")
ValueError: Only possitive values are supported

```

## User-defined exceptions
Programs may name their own exceptions by creating a new exception class. Exceptions should typically be derived from the Exception class, either directly or indirectly.

Exception classes can be defined which do anything any other class can do, but are usually kept simple, often only offering a number of attributes that allow information about the error to be extracted by handlers for the exception. When creating a module that can raise several distinct errors, a common practice is to create a base class for exceptions defined by that module, and subclass that to create specific exception classes for different error conditions:
```python
class NegativeValueError(ValueError):
    """
    Raise an exception in case of negative value
    """
    def __init__(self, message, value):
        self.message = message
        self.value = value

x = -2
if x < 0:
    raise NegativeValueError("Negative values are  not supported", x)
```
```shell
Traceback (most recent call last):
  File "/home/andriy/Workspace/test.py", line 10, in <module>
    raise NegativeValueError("Negative values are  not supported", x)
__main__.NegativeValueError: ('Negative values are  not supported', -2)

Process finished with exit code 1
```
## The AssertionError Exception
**TODO**

## References
1. [Exception and Error Handling in Python](https://www.datacamp.com/community/tutorials/exception-handling-python)
2. [Built-in Exceptions](https://docs.python.org/3/library/exceptions.html)
3. [Errors ans Exceptions](https://docs.python.org/3/tutorial/errors.html)