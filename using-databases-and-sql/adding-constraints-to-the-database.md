## Adding constraints to the database

We can also use an index to enforce a constraint (i.e. rules) on our database
operations. The most common constraint is a _uniqueness constraint_ which insists
that all of the values in a column are unique. We can add the optional
`UNIQUE` keyword, to the `CREATE INDEX` statement to tell the database
that we would like it to enforce the constraint on our SQL. We can drop and
re-create the `artist_name` index with a `UNIQUE` constraint as follows.

```text
DROP INDEX artist_name;
CREATE UNIQUE INDEX artist_name ON Artist(name);
```

If we try to insert 'Frank Sinatra' a second time, it will fail
with an error.

```python
sqlite> SELECT * FROM Artist;
1|Frank Sinatra|blue
sqlite> INSERT INTO Artist (name, eyes)
   ...>    VALUES ('Frank Sinatra', 'blue');
Runtime error: UNIQUE constraint failed: Artist.name (19)
sqlite>
```

We can tell the database to ignore any duplicate key errors
by adding the `IGNORE` keyword to the `INSERT` statement as follows:

```python
sqlite> INSERT OR IGNORE INTO Artist (name, eyes)
   ...>     VALUES ('Frank Sinatra', 'blue');
sqlite> SELECT id FROM Artist WHERE name='Frank Sinatra';
1
sqlite>
```

By combining an `INSERT OR IGNORE` and a `SELECT` we can insert a new
record if the name is not already there and whether or not the record
is already there, retrieve the _primary_ key of the record.

```python
sqlite> INSERT OR IGNORE INTO Artist (name, eyes)
   ...>      VALUES ('Elvis', 'blue');
sqlite> SELECT id FROM Artist WHERE name='Elvis';
2
sqlite> SELECT * FROM Artist;
1|Frank Sinatra|blue
2|Elvis|blue
sqlite>
```

Since we have not added a uniqueness constraint to the eye color
column, there is no problem having multiple 'Blue' values in the
`eye` column.

![Tracks, Albums, and Artists](height=1.5in@./images/tracks-albums-artists)

