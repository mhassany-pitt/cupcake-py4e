## Inheritance

Another powerful feature of object-oriented programming is the ability to
create a new class by extending an existing class. When extending a class,
we call the original class the _parent class_ and the new class the
_child class_.

For this example, we move our `PartyAnimal` class into its own file.
Then, we can 'import' the `PartyAnimal` class in a new file and extend it, as follows:

```python
from party import PartyAnimal

class CricketFan(PartyAnimal):

   def __init__(self, nam) :
       super().__init__(nam)
       self.points = 0

   def six(self):
      self.points = self.points + 6
      self.party()
      print(self.name,"points",self.points)

s = PartyAnimal("Sally")
s.party()
j = CricketFan("Jim")
j.party()
j.six()
print(dir(j))
```

When we define the `CricketFan` class, we indicate that we are extending
the `PartyAnimal` class. This means that all of the variables (`x`) and methods
(`party`) from the `PartyAnimal` class are _inherited_ by the `CricketFan` class.
For example, within the `six` method in the `CricketFan` class, we
call the `party` method from the `PartyAnimal` class.

We use a special syntax in the `__init__()` method in the `CricketFan` class to ensure
that we call the `__init__()` method in the `PartyAnimal` so that whatever setup
that `PartyAnimal` needs is done in addition to the setup needed for the `CricketFan`
extensions.

```python
   def __init__(self, nam) :
       super().__init__(nam)
       self.points = 0
```

The `super()` syntax is telling Python to call the `__init__` method in the class that
we are extending. `PartyAnimal` is the super (or parent) class and `CricketFan`
is the sub (or child) class.

As the program executes, we create `s` and `j` as independent instances
of `PartyAnimal` and `CricketFan`. The `j` object has additional capabilities beyond
the `s` object.

```text
Sally constructed
Sally party count 1
Jim constructed
Jim party count 1
Jim party count 2
Jim points 6
['__class__', '__delattr__', ... '__weakref__',
'name', 'party', 'points', 'six', 'x']
```

In the `dir` output for the `j` object (instance of the `CricketFan` class), we see
that it has the attributes and methods of the parent class, as well as the attributes
and methods that were added when the class was extended to create the `CricketFan` class.

