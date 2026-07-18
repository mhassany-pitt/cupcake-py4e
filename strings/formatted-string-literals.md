## Formatted String Literals

A formatted string literal (often referred to simply as an f-string)
allows Python expressions to be used within string literals. This is
accomplished by prepending an `f` to the string literal and enclosing
expressions in curly braces `{}`.

For example, wrapping a variable name in curly braces inside an
f-string will cause it to be replaced by its value:

```python
>>> camels = 42
>>> f'{camels}'
'42'
```

The result is the string '42', which is not to be confused with the
integer value 42.

An expression can appear anywhere in the string, so you can embed a
value in a sentence:

```python
>>> camels = 42
>>> f'I have spotted {camels} camels.'
'I have spotted 42 camels.'
```

Several expressions can be included within a single string literal
in order to create more complex strings.

```python
>>> years = 3
>>> count = .1
>>> species = 'camels'
>>> f'In {years} years I have spotted {count} {species}.'
'In 3 years I have spotted 0.1 camels.'
```

Formatted string literals are powerful, and they can do even more than is covered
here. You can read more about them at

<https://docs.python.org/3/tutorial/inputoutput.html#formatted-string-literals>.

