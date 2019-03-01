## Strings Formatting
### Formatted Strings Literals, f-strings

In Python version 3.6, a new string formatting mechanism was introduced. This feature is formally named the Formatted String Literal, but is more usually referred to by its nickname f-string.
#### Interpolating Variables Into a String 
```python
>>> a = 2
>>> b = 4
>>> c = a + b
>>> f"The sum of {a} and {b} equals {c}"
'The sum of 2 and 4 equals 6'
```
or
```python
>>> f"The sum of {a} and {b} equals {a + b}"
'The sum of 2 and 4 equals 6'
>>>
```

### str.format()
```python
>>> "The sum of {} and {} equals {}".format(a, b, c)
'The sum of 2 and 4 equals 6'
>>> "The sum of {0} and {1} equals {2}".format(a, b, c)
'The sum of 2 and 4 equals 6'
>>> "The sum of {a} and {b} equals {c}".format(a=a, b=b, c=c)
'The sum of 2 and 4 equals 6'
```
 