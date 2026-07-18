## Logical operators

There are three _logical operators_: `and`,
`or`, and `not`. The semantics (meaning) of these
operators is similar to their meaning in English. For example,

`x > 0 and x < 10`

is true only if `x` is greater than 0 _and_ less than 10.

`n%2 == 0 or n%3 == 0` is true if _either_ of the conditions
is true, that is, if the number is divisible by 2 _or_ 3.

Finally, the `not` operator negates a boolean expression, so
`not (x > y)` is true if `x > y` is false.

```python
>>> x = 1
>>> y = 2
>>> x > y
False
>>> not (x > y)
True
```

Strictly speaking, the operands of the logical operators should be
boolean expressions, but Python is not very strict. Any nonzero number
is interpreted as "true."

```python
>>> 17 and True
True
```

This flexibility can be useful in some situations, but there are some subtleties to it that
might be confusing. You might want to avoid it until you are sure you
know what you are doing.

