## Multiple tables and basic data modeling

The real power of a relational database is when we create multiple
tables and make links between those tables. The act of deciding how to
break up your application data into multiple tables and establishing the
relationships between the tables is called _data
modeling_. The design document that shows the tables and their
relationships is called a _data model_.

Data modeling is a relatively sophisticated skill and we will only
introduce the most basic concepts of relational data modeling in this
section. For more detail on data modeling you can start with:

<http://en.wikipedia.org/wiki/Relational_model>

Lets say for our tracks database we wanted to track the name of the
`artist` for each track in addition to the `title` and number of
plays for each track. A simple approach might be to simply add another
column to the database called `artist` and put the name of the artist
in the column as follows:

```sql
DROP TABLE IF EXISTS Track;
CREATE TABLE Track (title TEXT, plays INTEGER, artist TEXT);
```

Then we could insert a few tracks into our table.

```sql
INSERT INTO Track (title, plays, artist)
    VALUES ('My Way', 15, 'Frank Sinatra');
INSERT INTO Track (title, plays, artist)
    VALUES ('New York', 25, 'Frank Sinatra');
```

If we were to look at our data with a `SELECT * FROM Track` statement,
it looks like we have done a fine job.

```bash
sqlite> SELECT * FROM Track;
My Way|15|Frank Sinatra
New York|25|Frank Sinatra
sqlite>
```

We have made a _very bad error_ in our data modeling. We have violated the rules
of _database normalization_.

<https://en.wikipedia.org/wiki/Database_normalization>

While database normalization seems very complex on the surface and contains a lot
of mathematical justifications, for now we can reduce it all into one simple rule that
we will follow.

We should never put the same string data in a column more than once. If
we need the data more than once, we create a numeric _key_ for the data and
reference the actual data using this key. Especially if the multiple
entries refer to the same object.

To demonstrate the slippery slope we are going down by assigning string columns
to our database model, think about how we would change the data model if we
wanted to keep track of the eye color of our artists? Would we do this?

```sql
DROP TABLE IF EXISTS Track;
CREATE TABLE Track (title TEXT, plays INTEGER,
    artist TEXT, eyes TEXT);
INSERT INTO Track (title, plays, artist, eyes)
    VALUES ('My Way', 15, 'Frank Sinatra', 'Blue');
INSERT INTO Track (title, plays, artist, eyes)
    VALUES ('New York', 25, 'Frank Sinatra', 'Blue');
```

Since Frank Sinatra recorded over 1200 songs, are we really going
to put the string 'Blue' in 1200 rows in our `Track` table. And
what would happen if we decided his eye color was 'Light Blue'? Something
just does not feel right.

The correct solution is to create a table
for the each `Artist` and store all the data about the artist in
that table. And then somehow we need to make a connection between
a row in the `Track` table to a row in the `Artist` table. Perhaps
we could call this "link" between two "tables" a "relationship" between
two tables. And that is exactly what database experts decided to all these
links.

Lets make an `Artist` table as follows:

```sql
DROP TABLE IF EXISTS Artist;
CREATE TABLE Artist (name TEXT, eyes TEXT);
INSERT INTO Artist (name, eyes)
   VALUES ('Frank Sinatra', 'blue');
```

Now we have two tables but we need a way to _link_ rows in the two tables.
To do this, we need what we call 'keys'. These keys will just be integer numbers
that we can use to lookup a row in different table. If we are going to make
links to rows inside of a table, we need to add a _primary key_ to the rows in the
table. By convention we usually name the primary key column 'id'. So our
`Artist` table looks as follows:

```sql
DROP TABLE IF EXISTS Artist;
CREATE TABLE Artist (id INTEGER, name TEXT, eyes TEXT);
INSERT INTO Artist (id, name, eyes)
   VALUES (42, 'Frank Sinatra', 'blue');
```

Now we have a row in the table for 'Frank Sinatra' (and his eye color) and
a primary key of '42' to use to link our tracks to him. So we alter our
Track table as follows:

```sql
DROP TABLE IF EXISTS Track;
CREATE TABLE Track (title TEXT, plays INTEGER,
    artist_id INTEGER);
INSERT INTO Track (title, plays, artist_id)
    VALUES ('My Way', 15, 42);
INSERT INTO Track (title, plays, artist_id)
    VALUES ('New York', 25, 42);
```

The `artist_id` column is an integer, and by naming convention is
a _foreign key_ pointing at a _primary_ key in the `Artist` table.
We call it a foreign key because it is pointing to a row in a different
table.

Now we are following the rules of database normalization, but when we
want to get data out of our database, we don't want to see the 42, we
want to see the name and eye color of the artist. To do this we use the
`JOIN` keyword in our SELECT statement.

```sql
SELECT title, plays, name, eyes
FROM Track JOIN Artist
ON Track.artist_id = Artist.id;
```

The `JOIN` clause includes an `ON` condition that defines how the rows are to
to be connected. For each row in `Track` add the data from `Artist` from
the row where `artist_id` `Track` table matches the `id` from the `Artist`
table.

The output would be:

```text
My Way|15|Frank Sinatra|blue
New York|25|Frank Sinatra|blue
```

While it might seem a little clunky and your instincts might tell you that
it would be faster just to keep the data in one table, it turns out
the limit on database performance is how much data needs to be scanned
when retrieving a query. While the details are very complex, integers
are a lot smaller than strings (especially Unicode) and far quicker
to move and compare.

