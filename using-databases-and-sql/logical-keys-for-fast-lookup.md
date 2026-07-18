## Logical keys for fast lookup

If we had a table full of artists and a table full of tracks, each with a
foreign key link to a row in a table full of artists and we wanted to list
all the tracks that were sung by 'Frank Sinatra' as follows:

```sql
SELECT title, plays, name, eyes
FROM Track JOIN Artist
ON Track.artist_id = Artist.id
WHERE Artist.name = 'Frank Sinatra';
```

Since we have two tables and a foreign key between the two tables, our
data is well-modeled, but if we are going to have millions of records
in the `Artist` table and going to do a lot of lookups by artist name,
we would benefit if we gave the database a hint about our intended use
of the `name` column.

We do this by adding an "index" to a text column that we intend to use
in `WHERE` clauses:

```sql
CREATE INDEX artist_name ON Artist(name);
```

When the database has been told that an index is needed on a column in
a table, it stores extra information to make it possible to look up a
row more quickly using the indexed field (`name` in this example). Once
you request that an index be created, there is nothing special that is needed
in the SQL to access the table. The database keeps the index up to date
as data is inserted, deleted, and updated, and uses it automatically if it will
increase the performance of a database query.

These text columns that are used to find rows based on some information
in the "real world" like the name of an artist are called _Logical keys_.

