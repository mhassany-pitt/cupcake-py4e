## String methods

Strings are an example of Python _objects_. An object
contains both data (the actual string itself) and
_methods_, which are effectively functions that are built
into the object and are available to any _instance_ of
the object.

Python has a function called `dir` which lists the methods
available for an object. The `type` function shows the type
of an object and the `dir` function shows the available
methods.

```python
>>> stuff = 'Hello world'
>>> type(stuff)
<class 'str'>
>>> dir(stuff)
[... 'capitalize', 'casefold', 'center', 'count', 'encode',
'endswith', 'expandtabs', 'find', 'format', 'format_map',
'index', 'isalnum', 'isalpha', 'isdecimal', 'isdigit',
'isidentifier', 'islower', 'isnumeric', 'isprintable',
'isspace', 'istitle', 'isupper', 'join', 'ljust', 'lower',
'lstrip', 'maketrans', 'partition', 'replace', 'rfind',
'rindex', 'rjust', 'rpartition', 'rsplit', 'rstrip',
'split', 'splitlines', 'startswith', 'strip', 'swapcase',
'title', 'translate', 'upper', 'zfill']
>>> help(str.capitalize)
Help on method_descriptor:

capitalize(self, /)
    Return a capitalized version of the string.

    More specifically, make the first character have upper
    case and the rest lower case.
>>>
```

While the `dir` function lists the methods, and you can use
`help` to get some simple documentation on a method, a better
source of documentation for string methods would be

<https://docs.python.org/library/stdtypes.html#string-methods>.

Calling a _method_ is similar to calling a function (it
takes arguments and returns a value) but the syntax is different. We call
a method by appending the method name to the variable name using the
period as a delimiter.

For example, the method `upper` takes a string and returns a
new string with all uppercase letters:

Instead of the function syntax `upper(word)`, it uses the
method syntax `word.upper()`.

```python
>>> word = 'banana'
>>> new_word = word.upper()
>>> print(new_word)
BANANA
```

This form of dot notation specifies the name of the method,
`upper`, and the name of the string to apply the method to,
`word`. The empty parentheses indicate that this method takes
no argument.

A method call is called an _invocation_; in this case, we
would say that we are invoking `upper` on the
`word`.

For example, there is a string method named `find` that
searches for the position of one string within another:

```python
>>> word = 'banana'
>>> index = word.find('a')
>>> print(index)
1
```

In this example, we invoke `find` on `word` and
pass the letter we are looking for as a parameter.

The `find` method can find substrings as well as characters:

```python
>>> word.find('na')
2
```

It can take as a second argument the index where it should start:

```python
>>> word.find('na', 3)
4
```

One common task is to remove white space (spaces, tabs, or newlines)
from the beginning and end of a string using the `strip`
method:

```python
>>> line = '  Here we go  '
>>> line.strip()
'Here we go'
```

Some methods such as _startswith_ return boolean values.

```python
>>> line = 'Have a nice day'
>>> line.startswith('Have')
True
>>> line.startswith('h')
False
```

You will note that `startswith` requires case to match, so
sometimes we take a line and map it all to lowercase before we do any
checking using the `lower` method.

```python
>>> line = 'Have a nice day'
>>> line.startswith('h')
False
>>> line.lower()
'have a nice day'
>>> line.lower().startswith('h')
True
```

In the last example, the method `lower` is called and then we
use `startswith` to see if the resulting lowercase string
starts with the letter "h". As long as we are careful with the order, we
can make multiple method calls in a single expression.

**Exercise 4:** There is a string method called `count` that is similar to
the function in the previous exercise. Read the documentation of this
method at:

<https://docs.python.org/library/stdtypes.html#string-methods>

Write an invocation that counts the number of times the letter a occurs
in "banana".

