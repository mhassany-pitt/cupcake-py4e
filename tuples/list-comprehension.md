## List comprehension

Sometimes you want to create a sequence by using data from another sequence.
You can achieve this by writing a for loop and appending one item at a time.
For example, if you wanted to convert a list of strings -- each string storing digits
-- into numbers that you can sum up, you would write:

```python
list_of_ints_in_strings = ['42', '65', '12']
list_of_ints = []
for x in list_of_ints_in_strings:
    list_of_ints.append(int(x))

print(sum(list_of_ints))
```

With list comprehension, the above code can be written in a more compact manner:

```python
list_of_ints_in_strings = ['42', '65', '12']
list_of_ints = [ int(x) for x in list_of_ints_in_strings ]
print(sum(list_of_ints))
```
