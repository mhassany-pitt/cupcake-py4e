## Tuple assignment

One of the unique syntactic features of the Python language is the
ability to have a tuple on the left side and a sequence on the right side of an assignment statement.
This allows you to assign more than one variable at a time to the given sequence.

In this example we have a two-element tuple and
assign the first and second elements of the tuple to the variables
`x` and `y` in a single statement.

```python
>>> m = ( 'have', 'fun' )
>>> x, y = m
>>> x
'have'
>>> y
'fun'
>>>
```

This is more general than tuple-to-tuple assignment. Both tuples and lists
are sequences, so this syntax works with a two element list as well.

```python
>>> m = [ 'have', 'fun' ]
>>> x, y = m
>>> x
'have'
>>> y
'fun'
>>>
```

It is not magic, Python _roughly_ translates the tuple assignment syntax
to be the following:^[Python does not translate the syntax literally. For example, if
you try this with a dictionary, it will not work as you might expect.]

```python
>>> m = ( 'have', 'fun' )
>>> x = m[0]
>>> y = m[1]
>>> x
'have'
>>> y
'fun'
>>>
```

Stylistically when we use a tuple on the left side of the assignment
statement, we omit the parentheses, but the following is an equally
valid syntax:

```python
>>> m = ( 'have', 'fun' )
>>> (x, y) = m
>>> x
'have'
>>> y
'fun'
>>>
```

A particularly clever application of tuple assignment allows us to
_swap_ the values of two variables in a single statement:

```python
>>> a, b = b, a
```

Both sides of this statement are tuples, but the left side is a tuple of
variables; the right side is a tuple of expressions. Each value on the
right side is assigned to its respective variable on the left side. All
the expressions on the right side are evaluated before any of the
assignments.

The number of variables on the left and the number of values on the
right must be the same:

```python
>>> a, b = 1, 2, 3
ValueError: too many values to unpack
```

More generally, the right side can be any kind of sequence (string,
list, or tuple). For example, to split an email address into a user name
and a domain, you could write:

```python
>>> addr = 'monty@python.org'
>>> uname, domain = addr.split('@')
```

The return value from `split` is a list with two elements;
the first element is assigned to `uname`, the second to
`domain`.

```python
>>> print(uname)
monty
>>> print(domain)
python.org
```
