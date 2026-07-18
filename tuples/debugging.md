## Debugging

Lists, dictionaries and tuples are known generically as *data
structures*; in this chapter we are starting to see compound
data structures, like lists of tuples, and dictionaries that contain
tuples as keys and lists as values. Compound data structures are useful,
but they are prone to what I call *shape errors*; that
is, errors caused when a data structure has the wrong type, size, or
composition, or perhaps you write some code and forget the shape of your
data and introduce an error. For example, if you are expecting a list with one integer and I give you a plain old integer (not in a list), it won't work.

