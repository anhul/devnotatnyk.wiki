An iterator is an object that can be iterated upon, meaning that you can traverse through all the values.
Technically, in Python, an iterator is an object which implements the iterator protocol, which consists of the methods `__iter__()` and `__next__()`. Or in other words, to create an object/class as an iterator you have to implement the methods `__iter__()` and `__next__()` to your object.

- `__iter__` returns the iterator object itself. This is used in `for` and `in` statements.
- `__next__` method returns the next value from the iterator. If there are no more items to return then it should raise `StopIteration` exception.

```Python
class NaturalNumber:
    """Generate natural numbers"""
    def __init__(self, number):
        """Initialize object at creation"""
        self.natural = 1
        self.number = number

    def __iter__(self):
        """
        Return an object itself but as an iterator.
        Make it possible to use object in 'for' and 'in' statements
        """
        self.natural = 1
        return self

    def __next__(self):
        """Return the next value"""
        if self.natural > self.number:
            raise StopIteration
        self.natural += 1 # keeps the state of an iterator
        return self.natural - 1
```
```Python
# Create new object of a class NaturalNumber
# It is not an iterator yet
n = NaturalNumber(3)
print("n:", type(n), id(n))
# Return the same object of a class NaturalNumber
# But now it gets an iterator behavior
n_iter = iter(n)
print("n_iter:", type(n_iter), id(n_iter))
```
Output
```
n: <class '__main__.NaturalNumber'> 21097808
n_iter: <class '__main__.NaturalNumber'> 21097808
```
For loop makes an object as an iterator by applying `__iter__()` first and then gets values by `__next__()`.
When for loop catches `StopIteration` exception, its execution is stopped.
```Python
n = NaturalNumber(3)
for i in n:
    print("Next:",i)
```
Output
```
Next: 1
Next: 2
Next: 3
```
Traverse trough object values using `next()` method. `StopIteration` is raised when trying to move over the last value.
```Python
n = NaturalNumber(3)
next(n)
next(n)
next(n)
next(n)
```
Output
```
File "<path>/iterator_test.py", line 19, in __next__
    raise StopIteration
StopIteration
```