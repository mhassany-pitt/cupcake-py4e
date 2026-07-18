## A string is a sequence

A string is a _sequence_ of characters. You can access
the characters one at a time with the bracket operator:

```python
>>> fruit = 'banana'
>>> letter = fruit[1]
```

The second statement extracts the character at index position 1 from the
`fruit` variable and assigns it to the `letter`
variable.

The expression in brackets is called an _index_. The
index indicates which character in the sequence you want (hence the
name).

But you might not get what you expect:

```python
>>> print(letter)
a
```

For most people, the first letter of "banana" is "b", not
"a". But in Python, the index is an offset from the beginning
of the string, and the offset of the first letter is zero.

```python
>>> letter = fruit[0]
>>> print(letter)
b
```

So "b" is the 0th letter ("zero-th") of "banana",
"a" is the 1th letter ("one-th"), and "n" is the
2th ("two-th") letter.

![String Indexes](height=0.75in@./images/string)

You can use any expression, including variables and operators, as an
index, but the value of the index has to be an integer. Otherwise you
get:

```python
>>> letter = fruit[1.5]
TypeError: string indices must be integers
```

