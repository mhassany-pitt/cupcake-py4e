## Definite loops using `for`

Sometimes we want to loop through a _set_ of things such
as a list of words, the lines in a file, or a list of numbers. When we
have a list of things to loop through, we can construct a _definite_
loop using a `for` statement. We call the `while`
statement an _indefinite_ loop because it simply loops until some
condition becomes `False`, whereas the `for` loop
is looping through a known set of items so it runs through as many
iterations as there are items in the set.

The syntax of a `for` loop is similar to the
`while` loop in that there is a `for` statement
and a loop body:

```python
friends = ['Joseph', 'Glenn', 'Sally']
for friend in friends:
    print('Happy New Year:', friend)
print('Done!')
```

In Python terms, the variable `friends` is a list^[We will examine lists
in more detail in a later chapter.] of
three strings and the `for` loop goes through the list and
executes the body once for each of the three strings in the list
resulting in this output:

```bash
Happy New Year: Joseph
Happy New Year: Glenn
Happy New Year: Sally
Done!
```

Translating this `for` loop to English is not as direct as
the `while`, but if you think of friends as a
_set_, it goes like this: "Run the statements in the body
of the for loop once for each friend _in_ the set named friends."

Looking at the `for` loop, _for_ and
_in_ are reserved Python keywords, and
`friend` and `friends` are variables.

```python
for friend in friends:
    print('Happy New Year:', friend)
```

In particular, `friend` is the _iteration
variable_ for the for loop. The variable `friend`
changes for each iteration of the loop and controls when the
`for` loop completes. The _iteration variable_
steps successively through the three strings stored in the
`friends` variable.
