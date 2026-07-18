# Dictionaries

A _dictionary_ is like a list, but more general. In a
list, the index positions have to be integers; in a dictionary, the
indices can be (almost) any type.

You can think of a dictionary as a mapping between a set of indices
(which are called _keys_) and a set of values. Each key
maps to a value. The association of a key and a value is called a
_key-value pair_ or sometimes an _item_.

As an example, we'll build a dictionary that maps from English to
Spanish words, so the keys and the values are all strings.

The function `dict` creates a new dictionary with no items.
Because `dict` is the name of a built-in function, you should
avoid using it as a variable name.

```python
>>> eng2sp = dict()
>>> print(eng2sp)
{}
```

The curly brackets, `{}`, represent an empty dictionary. To add items to
the dictionary, you can use square brackets:

```python
>>> eng2sp['one'] = 'uno'
```

This line creates an item that maps from the key `'one'` to
the value "uno". If we print the dictionary again, we see a key-value
pair with a colon between the key and value:

```python
>>> print(eng2sp)
{'one': 'uno'}
```

This output format is also an input format. For example, you can create
a new dictionary with three items.

```python
>>> eng2sp = {'one': 'uno', 'two': 'dos', 'three': 'tres'}
>>> print(eng2sp)
{'one': 'uno', 'two': 'dos', 'three': 'tres'}
```

Since Python 3.7x the order of key-value pairs is the same as their input
order, i.e. dictionaries are now ordered structures.

But that doesn't really matter because the elements of a dictionary are never
indexed with integer indices. Instead, you use the keys to look up the
corresponding values:

```python
>>> print(eng2sp['two'])
'dos'
```

The key `'two'` always maps to the value "dos" so the order
of the items doesn't matter.

If the key isn't in the dictionary, you get an exception:

```python
>>> print(eng2sp['four'])
KeyError: 'four'
```

The `len` function works on dictionaries; it returns the
number of key-value pairs:

```python
>>> len(eng2sp)
3
```

The `in` operator works on dictionaries; it tells you whether
something appears as a _key_ in the dictionary (appearing as a value is
not good enough).

```python
>>> 'one' in eng2sp
True
>>> 'uno' in eng2sp
False
```

To see whether something appears as a value in a dictionary, you can use
the method `values`, which returns the values as a type that can be converted
to a list, and then use the `in` operator:

```python
>>> vals = list(eng2sp.values())
>>> 'uno' in vals
True
```

The `in` operator uses different algorithms for lists and
dictionaries. For lists, it uses a linear search algorithm. As the list
gets longer, the search time gets longer in direct proportion to the
length of the list. For dictionaries, Python uses an algorithm called a
_hash table_ that has a remarkable property: the
`in` operator takes about the same amount of time no matter
how many items there are in a dictionary. I won't explain why hash
functions are so magical, but you can read more about it at
[wikipedia.org/wiki/Hash_table](https://wikipedia.org/wiki/Hash_table).^[If you
do want to learn more about hash tables, there is a course at https://www.cc4e.com
that explores how the programming language C implements a Python
dictionary.]

**Exercise 1:** Download a copy of the file

[www.py4e.com/code3/words.txt](http://www.py4e.com/code3/words.txt)

Write a program that reads the words in _words.txt_ and
stores them as keys in a dictionary. It doesn't matter what the values
are. Then you can use the `in` operator as a fast way to
check whether a string is in the dictionary.
