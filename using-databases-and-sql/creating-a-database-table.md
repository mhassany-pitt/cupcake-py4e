## Creating a database table

Databases require more defined structure than Python lists or
dictionaries^[SQLite actually does allow some flexibility in the type of data
stored in a column, but we will keep our data types strict in this
chapter so the concepts apply equally to other database systems such
as MySQL.].

When we create a database _table_ we must tell the
database in advance the names of each of the _columns_ in
the table and the type of data which we are planning to store in each
_column_. When the database software knows the type of
data in each column, it can choose the most efficient way to store and
look up the data based on the type of data.

You can look at the various data types supported by SQLite at the
following url:

<http://www.sqlite.org/datatypes.html>

Defining structure for your data up front may seem inconvenient at the
beginning, but the payoff is fast access to your data even when the
database contains a large amount of data.

The code to create a database file and a table named `Track`
with two columns in the database is as follows:

```python
import sqlite3

conn = sqlite3.connect('music.sqlite')
cur = conn.cursor()

cur.execute('DROP TABLE IF EXISTS Track')
cur.execute('CREATE TABLE Track (title TEXT, plays INTEGER)')

conn.close()
```

The `connect` operation makes a "connection" to the database
stored in the file `music.sqlite` in the current directory.
If the file does not exist, it will be created. The reason this is
called a "connection" is that sometimes the database is stored on a
separate "database server" from the server on which we are running our
application. In our simple examples the database will just be a local
file in the same directory as the Python code we are running.

A _cursor_ is like a file handle that we can use to
perform operations on the data stored in the database. Calling
`cursor()` is very similar conceptually to calling
`open()` when dealing with text files.

![A Database Cursor](height=2.0in@./images/cursor)

Once we have the cursor, we can begin to execute commands on the
contents of the database using the `execute()` method.

Database commands are expressed in a special language that has been
standardized across many different database vendors to allow us to learn
a single database language. The database language is called
_Structured Query Language_ or _SQL_ for
short.

<http://en.wikipedia.org/wiki/SQL>

In our example, we are executing two SQL commands in our database. As a
convention, we will show the SQL keywords in uppercase and the parts of
the command that we are adding (such as the table and column names) will
be shown in lowercase.

The first SQL command removes the `Track` table from the
database if it exists. This pattern is simply to allow us to run the
same program to create the `Track` table over and over again
without causing an error. Note that the `DROP TABLE` command
deletes the table and all of its contents from the database (i.e., there
is no "undo").

```python
cur.execute('DROP TABLE IF EXISTS Track ')
```

The second command creates a table named `Track` with a text
column named `title` and an integer column named
`plays`.

```python
cur.execute('CREATE TABLE Track (title TEXT, plays INTEGER)')
```

Now that we have created a table named `Track`, we can put
some data into that table using the SQL `INSERT` operation.
Again, we begin by making a connection to the database and obtaining the
`cursor`. We can then execute SQL commands using the cursor.

The SQL `INSERT` command indicates which table we are using
and then defines a new row by listing the fields we want to include
`(title, plays)` followed by the `VALUES` we want
placed in the new row. We specify the values as question marks `(?,
?)` to indicate that the actual values are passed in as a tuple
`( 'My Way', 15 ) ` as the second parameter to the
`execute()` call.

```python
import sqlite3

conn = sqlite3.connect('music.sqlite')
cur = conn.cursor()

cur.execute('INSERT INTO Track (title, plays) VALUES (?, ?)', 
    ('Thunderstruck', 20))
cur.execute('INSERT INTO Track (title, plays) VALUES (?, ?)', 
    ('My Way', 15))
conn.commit()

print('Track:')
cur.execute('SELECT title, plays FROM Track')
for row in cur:
     print(row)

cur.execute('DELETE FROM Track WHERE plays < 100')
conn.commit()

cur.close()
```

First we `INSERT` two rows into our table and use
`commit()` to force the data to be written to the database
file.

![Rows in a Table](height=1.5in@./images/tracks)

Then we use the `SELECT` command to retrieve the rows we just
inserted from the table. On the `SELECT` command, we indicate
which columns we would like `(title, plays)` and indicate
which table we want to retrieve the data from. After we execute the
`SELECT` statement, the cursor is something we can loop
through in a `for` statement. For efficiency, the cursor does
not read all of the data from the database when we execute the
`SELECT` statement. Instead, the data is read on demand as we
loop through the rows in the `for` statement.

The output of the program is as follows:

```text
Track:
('Thunderstruck', 20)
('My Way', 15)
```

Our `for` loop finds two rows, and each row is a Python tuple
with the first value as the `title` and the second value as
the number of `plays`.

At the very end of the program, we execute an SQL command to
`DELETE` the rows we have just created so we can run the
program over and over. The `DELETE` command shows the use of
a `WHERE` clause that allows us to express a selection
criterion so that we can ask the database to apply the command to only
the rows that match the criterion. In this example the criterion happens
to apply to all the rows so we empty the table out so we can run the
program repeatedly. After the `DELETE` is performed, we also
call `commit()` to force the data to be removed from the
database.

