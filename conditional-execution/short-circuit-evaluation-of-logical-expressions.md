## Short-circuit evaluation of logical expressions

When Python is processing a logical expression such as
`x >= 2 and (x/y) > 2`, it evaluates the expression from left to right.
Because of the definition of `and`, if `x` is less
than 2, the expression `x >= 2` is `False` and so
the whole expression is `False` regardless of whether
`(x/y) > 2` evaluates to `True` or
`False`.

When Python detects that there is nothing to be gained by evaluating the
rest of a logical expression, it stops its evaluation and does not do
the computations in the rest of the logical expression. When the
evaluation of a logical expression stops because the overall value is
already known, it is called _short-circuiting_ the
evaluation.

While this may seem like a fine point, the short-circuit behavior leads
to a clever technique called the _guardian pattern_.
Consider the following code sequence in the Python interpreter:

```python
>>> x = 6
>>> y = 2
>>> x >= 2 and (x/y) > 2
True
>>> x = 1
>>> y = 0
>>> x >= 2 and (x/y) > 2
False
>>> x = 6
>>> y = 0
>>> x >= 2 and (x/y) > 2
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ZeroDivisionError: division by zero
>>>
```

The third calculation failed because Python was evaluating
`(x/y)` and `y` was zero, which causes a runtime
error. But the first and the second examples did _not_ fail because in the first calculation `y` was non zero and in the second one the first part of
these expressions `x >= 2` evaluated to `False` so
the `(x/y)` was not ever executed due to the
_short-circuit_ rule and there was no error.

We can construct the logical expression to strategically place a
_guard_ evaluation just before the evaluation that might
cause an error as follows:

```python
>>> x = 1
>>> y = 0
>>> x >= 2 and y != 0 and (x/y) > 2
False
>>> x = 6
>>> y = 0
>>> x >= 2 and y != 0 and (x/y) > 2
False
>>> x >= 2 and (x/y) > 2 and y != 0
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ZeroDivisionError: division by zero
>>>
```

In the first logical expression, `x >= 2` is
`False` so the evaluation stops at the `and`. In
the second logical expression, `x >= 2` is `True`
but `y != 0` is `False` so we never reach
`(x/y)`.

In the third logical expression, the `y != 0` is _after_ the
`(x/y) ` calculation so the expression fails with an error.

In the second expression, we say that `y != 0` acts as a
_guard_ to ensure that we only execute `(x/y)`
if `y` is non-zero.

