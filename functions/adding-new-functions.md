## Adding new functions

So far, we have only been using the functions that come with Python, but
it is also possible to add new functions. A _function
definition_ specifies the name of a new function and the
sequence of statements that execute when the function is called. Once we
define a function, we can reuse the function over and over throughout
our program.

Here is an example:

```python
def print_lyrics():
    print("I'm a lumberjack, and I'm okay.")
    print('I sleep all night and I work all day.')
```

`def` is a keyword that indicates that this is a function
definition. The name of the function is `print_lyrics`. The rules for
function names are the same as for variable names: letters, numbers and
some punctuation marks are legal, but the first character can't be a
number. You can't use a keyword as the name of a function, and you
should avoid having a variable and a function with the same name.

The empty parentheses after the name indicate that this function doesn't
take any arguments. Later we will build functions that take arguments as
their inputs.

The first line of the function definition is called the
_header_; the rest is called the _body_.
The header has to end with a colon and the body has to be indented. By
convention, the indentation is always four spaces. The body can contain
any number of statements.

If you type a function definition in interactive mode, the interpreter
prints ellipses (_..._) to let you know that the definition isn't
complete:

```python
>>> def print_lyrics():
...     print("I'm a lumberjack, and I'm okay.")
...     print('I sleep all night and I work all day.')
...
```

To end the function, you have to enter an empty line (this is not
necessary in a script).

Defining a function creates a variable with the same name.

```python
>>> print(print_lyrics)
<function print_lyrics at 0xb7e99e9c>
>>> print(type(print_lyrics))
<class 'function'>
```

The value of `print_lyrics` is a _function object_, which
has type "function".

The syntax for calling the new function is the same as for built-in
functions:

```python
>>> print_lyrics()
I'm a lumberjack, and I'm okay.
I sleep all night and I work all day.
```

Once you have defined a function, you can use it inside another
function. For example, to repeat the previous refrain, we could write a
function called `repeat_lyrics`:

```python
def repeat_lyrics():
    print_lyrics()
    print_lyrics()
```

And then call `repeat_lyrics`:

```python
>>> repeat_lyrics()
I'm a lumberjack, and I'm okay.
I sleep all night and I work all day.
I'm a lumberjack, and I'm okay.
I sleep all night and I work all day.
```

But that's not really how the song goes.
