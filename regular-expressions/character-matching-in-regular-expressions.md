## Character matching in regular expressions

There are a number of other special characters that let us build even
more powerful regular expressions. The most commonly used special
character is the period or full stop, which matches any character.

In the following example, the regular expression `F..m:` would match any
of the strings "From:", "Fxxm:", "F12m:", or "F!@m:" since the period
characters in the regular expression match any character.

```python
# Search for lines that start with 'F', followed by
# 2 characters, followed by 'm:'
import re
hand = open('mbox-short.txt')
for line in hand:
    line = line.rstrip()
    if re.search('^F..m:', line):
        print(line)
```

This is particularly powerful when combined with the ability to indicate
that a character can be repeated any number of times using the `*` or
`+` characters in your regular expression. These special characters mean
that instead of matching a single character in the search string, they
match zero-or-more characters (in the case of the asterisk) or
one-or-more of the characters (in the case of the plus sign).

We can further narrow down the lines that we match using a repeated
_wild card_ character in the following example:

```python
# Search for lines that start with From and have an at sign
import re
hand = open('mbox-short.txt')
for line in hand:
    line = line.rstrip()
    if re.search('^From:.+@', line):
        print(line)
```

The search string `^From:.+@` will successfully match lines that start
with "From:", followed by one or more characters (`.+`), followed by an
at-sign. So this will match the following line:

```text
From: stephen.marquard@uct.ac.za
```

You can think of the `.+` wildcard as expanding to match all the
characters between the colon character and the at-sign.

```text
From:.+@
```

It is good to think of the plus and asterisk characters as "pushy" or "greedy."
For example, the following string would match the last at-sign in the string
as the `.+` pushes outwards, the one in `cwen@iupui.edu`.

```text
From: stephen.marquard@uct.ac.za, csev@umich.edu, and cwen@iupui.edu
```

It is possible to tell an asterisk or plus sign not to be so "greedy."
If you append `?`, to make it `.*?` or `.+?`, your regex will match the
very first instance rather than the last instance. In the example above,
using `.+?@` would instead match the first at-sign, the one in
`stephen.marquard@uct.ac.za`. For more details, see the [Python documentation on greedy vs non-greedy quantifiers](https://docs.python.org/3/library/re.html).
