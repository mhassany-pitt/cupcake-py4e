## Many to many relationships in databases

Some data relationships cannot be modeled by a simple one-to-many relationship.
For example, lets say we are going to build a data model for a course management
system. There will be courses, users, and rosters. A user can be on the roster
for many courses and a course will have many users on its roster.

It is pretty simple to _draw_ a many-to-many relationship as shown in Figure .
We simply draw two tables and connect them with a line that has the "many" indicator on both
ends of the lines. The problem is how to _implement_ the relationship using primary keys and
foreign keys.

Before we explore how we implement many-to-many relationships, let's see if we could hack
something up by extending a one-to many relationship.

![A Many to Many Relationship](height=1.5in@./images/many-to-many)

If SQL supported the notion of arrays, we might try to define this:

```sql
CREATE TABLE Course (
    id     INTEGER PRIMARY KEY,
    title  TEXT UNIQUE
    student_ids ARRAY OF INTEGER;
);
```

Sadly, while this is a tempting idea, SQL does not support arrays.^[Some SQL dialects
support arrays but arrays do not scale well. NoSQL databases use arrays and
data replication but at a cost of database integrity. NoSQL is a story for another course
https://www.pg4e.com/ ]

Or we could just make long string and concatenate all the `User`
primary keys into a long string separated by commas.

```sql
CREATE TABLE Course (
    id     INTEGER PRIMARY KEY,
    title  TEXT UNIQUE
    student_ids ARRAY OF INTEGER;
);

INSERT INTO Course (title, student_ids)
VALUES( 'si311', '1,3,4,5,6,9,14');
```

This would be very inefficient because as the course roster grows in size
and the number of courses increases it becomes quite expensive to figure out
which courses have student 14 on their roster.

![A Many to Many Connector Table](height=1.5in@./images/many-to-many-verbose)

Instead of either of these approaches, we model a many-to-many relationship
using an additional table that we call a "junction table", "through table",
"connector table", or "join table" as shown in Figure . The purpose of this table is to
capture the _connection_ between _a_ course and _a_ student.

In a sense the table sits between the
`Course` and `User` table and has a one-to-many relationship to both tables.
By using an intermediate table we break a many-to-many relationship into
two one-to-many relationships. Databases are very good at modeling and processing
one-to-many relationships.

An example `Member` table would be as follows:

```sql
CREATE TABLE User (
    id     INTEGER PRIMARY KEY,
    name   TEXT UNIQUE
);

CREATE TABLE Course (
    id     INTEGER PRIMARY KEY,
    title  TEXT UNIQUE
);

CREATE TABLE Member (
    user_id     INTEGER,
    course_id   INTEGER,
    PRIMARY KEY (user_id, course_id)
);
```

Following our naming convention, `Member.user_id` and `Member.course_id` are foreign
keys pointing at the corresponding rows in the `User` and `Course` tables. Each entry
in the member table links a row in the `User` table to a row in the `Course` table by
going _through_ the `Member` table.

We indicate that the _combination_ of `course_id` and `user_id` is the `PRIMARY KEY`
for the `Member` table, also creating an uniqueness constraint for a `course_id` / `user_id`
combination.

Now lets say we need to insert a number of students into the rosters of a number of courses.
Lets assume the data comes to us in a JSON-formatted file with records like this:

```python
[
  [ "Charley", "si110"],
  [ "Mea", "si110"],
  [ "Hattie", "si110"],
  [ "Keziah", "si110"],
  [ "Rosa", "si106"],
  [ "Mea", "si106"],
  [ "Mairin", "si106"],
  [ "Zendel", "si106"],
  [ "Honie", "si106"],
  [ "Rosa", "si106"],
...
]
```

We could write code as follows to read the JSON file and insert the members of each
course roster into the database using the following code:

```python
import json
import sqlite3

conn = sqlite3.connect('rosterdb.sqlite')
cur = conn.cursor()

str_data = open('roster_data_sample.json').read()
json_data = json.loads(str_data)

for entry in json_data:

    name = entry[0]
    title = entry[1]

    print((name, title))

    cur.execute('''INSERT OR IGNORE INTO User (name)
        VALUES ( ? )''', ( name, ) )
    cur.execute('SELECT id FROM User WHERE name = ? ', (name, ))
    user_id = cur.fetchone()[0]

    cur.execute('''INSERT OR IGNORE INTO Course (title)
        VALUES ( ? )''', ( title, ) )
    cur.execute('SELECT id FROM Course WHERE title = ? ', (title, ))
    course_id = cur.fetchone()[0]

    cur.execute('''INSERT OR REPLACE INTO Member
        (user_id, course_id) VALUES ( ?, ? )''',
        ( user_id, course_id ) )

    conn.commit()
```

Like in a previous example, we first make sure that we have an entry
in the `User` table and know the primary key of the entry as well as
an entry in the `Course` table and know its primary key. We use the
'INSERT OR IGNORE' and 'SELECT' pattern so our code works regardless
of whether the record is in the table or not.

Our insert into the `Member` table is simply inserting the two integers
as a new or existing row depending on the constraint to make sure we do not
end up with duplicate entries in the `Member` table for a particular `user_id` /
`course_id` combination.

To reconstruct our data across all three tables, we again use `JOIN` / `ON` to
construct a `SELECT` query;

```python
sqlite> SELECT * FROM Course
   ...> JOIN Member ON Course.id = Member.course_id
   ...> JOIN User ON Member.user_id = User.id;
+----+-------+---------+-----------+----+---------+
| id | title | user_id | course_id | id |  name   |
+----+-------+---------+-----------+----+---------+
| 1  | si110 | 1       | 1         | 1  | Charley |
| 1  | si110 | 2       | 1         | 2  | Mea     |
| 1  | si110 | 3       | 1         | 3  | Hattie  |
| 1  | si110 | 4       | 1         | 4  | Lyena   |
| 1  | si110 | 5       | 1         | 5  | Keziah  |
| 1  | si110 | 6       | 1         | 6  | Ellyce  |
| 1  | si110 | 7       | 1         | 7  | Thalia  |
| 1  | si110 | 8       | 1         | 8  | Meabh   |
| 2  | si106 | 2       | 2         | 2  | Mea     |
| 2  | si106 | 10      | 2         | 10 | Mairin  |
| 2  | si106 | 11      | 2         | 11 | Zendel  |
| 2  | si106 | 12      | 2         | 12 | Honie   |
| 2  | si106 | 9       | 2         | 9  | Rosa    |
+----+-------+---------+-----------+----+---------+
sqlite>
```

You can see the three tables from left to right - `Course`, `Member`,
and `User` and you can see the connections between the primary keys and
foreign keys in each row of output.

