## Automatically creating primary keys

In the above example, we arbitrarily assigned Frank the primary key of 42.
However when we are inserting millions or rows, it is nice to have the database
automatically generate the values for the id column. We do this by declaring
the `id` column as a `PRIMARY KEY` and leave out the `id` value when inserting the
row:

```sql
DROP TABLE IF EXISTS Artist;
CREATE TABLE Artist (id INTEGER PRIMARY KEY,
    name TEXT, eyes TEXT);
INSERT INTO Artist (name, eyes)
   VALUES ('Frank Sinatra', 'blue');
```

Now we have instructed the database to auto-assign us a unique value to
the Frank Sinatra row. But we then need a way to have the database tell
us the `id` value for the recently inserted row. One way is to use a `SELECT`
statement to retrieve data from an SQLite built-in-function
called `last_insert_rowid()`.

```python
sqlite> DROP TABLE IF EXISTS Artist;
sqlite> CREATE TABLE Artist (id INTEGER PRIMARY KEY,
   ...>     name TEXT, eyes TEXT);
sqlite> INSERT INTO Artist (name, eyes)
   ...>    VALUES ('Frank Sinatra', 'blue');
sqlite> select last_insert_rowid();
1
sqlite> SELECT * FROM Artist;
1|Frank Sinatra|blue
sqlite>
```

Once we know the `id` of our 'Frank Sinatra' row, we can use it
when we `INSERT` the tracks into the `Track` table. As a general
strategy, we add these `id` columns to any table we create:

```python
sqlite> DROP TABLE IF EXISTS Track;
sqlite> CREATE TABLE Track (id INTEGER PRIMARY KEY,
   ...>     title TEXT, plays INTEGER, artist_id INTEGER);
```

Note that the `artist_id` value is the new auto-assigned row in the
`Artist` table and that while we added an `INTEGER PRIMARY KEY` to
the `Track` table, we did not include `id` in the list of fields
on the `INSERT` statements into the `Track` table. Again
this tells the database to choose a unique value for us for the
`id` column.

```python
sqlite> INSERT INTO Track (title, plays, artist_id)
   ...>     VALUES ('My Way', 15, 1);
sqlite> select last_insert_rowid();
1
sqlite> INSERT INTO Track (title, plays, artist_id)
   ...>     VALUES ('New York', 25, 1);
sqlite> select last_insert_rowid();
2
sqlite>
```

You can call `SELECT last_insert_rowid();` after each of the inserts
to retrieve the value that the database assigned to the `id` of each newly
created row. Later when we are coding in Python, we can ask for the `id`
value in our code and store it in a variable for later use.

