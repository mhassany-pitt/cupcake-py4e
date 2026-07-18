## Math functions

Python has a `math` module that provides most of the familiar
mathematical functions. Before we can use the module, we have to import
it:

```python
>>> import math
```

This statement creates a _module object_ named math. If
you print the module object, you get some information about it:

```python
>>> print(math)
<module 'math' (built-in)>
```

The module object contains the functions and variables defined in the
module. To access one of the functions, you have to specify the name of
the module and the name of the function, separated by a dot (also known
as a period). This format is called _dot notation_.

```python
>>> ratio = signal_power / noise_power
>>> decibels = 10 * math.log10(ratio)

>>> radians = 0.7
>>> height = math.sin(radians)
```

The first example computes the logarithm base 10 of the signal-to-noise
ratio. The math module also provides a function called `log`
that computes logarithms base e.

The second example finds the sine of `radians`. The name of
the variable is a hint that `sin` and the other trigonometric
functions (`cos`, `tan`, etc.) take arguments in
radians. To convert from degrees to radians, divide by 360 and multiply
by $2
\pi$:

```python
>>> degrees = 45
>>> radians = degrees / 360.0 * 2 * math.pi
>>> math.sin(radians)
0.7071067811865476
```

The expression `math.pi` gets the variable `pi`
from the math module. The value of this variable is an approximation of
$\pi$, accurate to about 15 digits.

If you know your trigonometry, you can check the previous result by
comparing it to the square root of two divided by two:

```python
>>> math.sqrt(2) / 2.0
0.7071067811865476
```
