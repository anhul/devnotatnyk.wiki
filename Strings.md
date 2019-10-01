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
## Built-in String Methods
### str.replace()
Replaces a specified phrase with another specified phrase. Occurrences of the specified phrase will be replaced, if nothing else is specified.
```python
>>> s = "Str to test replace method"   
>>> s.replace(" ", "-")
#Replace first two occurences
'Str-to-test-replace-method'
>>> s.replace(" ", "-", 2)
'Str-to-test replace method'
#Remove spaces
>> s.replace(" ", "")
'Strtotestreplacemethod'
#Empty string replacement
>>> s = ""
>>> s.replace("", "new string")
'new string'
#Intersections in the string
>>> s = "bababababa"
>>> s.replace("baba", "cccc")
'ccccccccba'
>>> s = "Str to test replace method\n"
# New line character replacement
>>> s.replace("\n", "")
'Str to test replace method'
```

## References
1. [Strings and Character Data in Python](https://realpython.com/python-strings/)
2. [Python String Formatting Best Practices](https://realpython.com/python-string-formatting/#which-string-formatting-method-should-you-use)
3. [Python 3's f-Strings: An Improved String Formatting Syntax (Guide)](https://realpython.com/python-f-strings/#f-strings-a-new-and-improved-way-to-format-strings-in-python)
4. [Python String Methods](https://www.w3schools.com/python/python_ref_string.asp)
