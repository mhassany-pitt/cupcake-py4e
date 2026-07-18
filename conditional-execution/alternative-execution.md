## Alternative execution

A second form of the `if` statement is _alternative
execution_, in which there are two possibilities and the
condition determines which one gets executed. The syntax looks like
this:

```python
if x % 2 == 0:
    print('x is even')
else:
    print('x is odd')
```

If the remainder when `x` is divided by 2 is 0, then we know
that `x` is even, and the program displays a message to that
effect. If the condition is false, the second set of statements is
executed.

![If-Then-Else Logic](height=1.5in@./images/if-else)

Since the condition must either be true or false, exactly one of the
alternatives will be executed. The alternatives are called
_branches_, because they are branches in the flow of
execution.

