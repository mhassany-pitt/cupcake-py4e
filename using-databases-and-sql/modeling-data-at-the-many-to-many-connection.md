## Modeling data at the many-to-many connection

While we have presented the "join table" as having two foreign keys making a connection
between rows in two tables, this is the simplest form of a join table. It is quite
common to want to add some data to the connection itself.

Continuing with our example of users, courses, and rosters to model a
simple learning management system, we will also need to understand the _role_
that each user is assigned in each course.

If we first try to solve this by adding an "instructor" flag to the `User` table,
we will find that this does not work because a user can be a instructor in one
course and a student in another course. If we add an `instructor_id` to
the `Course` table it will not work because a course can have multiple
instructors. And there is no one-to-many hack that can deal with the fact that
the number of roles will expand into roles like Teaching Assistant or Parent.

But if we simply add a `role` column to the `Member` table - we can represent
a wide range of roles, role combinations, etc.

Lets change our member table as follows:

```sql
DROP TABLE Member;

CREATE TABLE Member (
    user_id     INTEGER,
    course_id   INTEGER,
    role        INTEGER,
    PRIMARY KEY (user_id, course_id)
);
```

For simplicity, we will decide that zero in the role means "student" and one in the
`role` means instructor. Lets assume our JSON data is augmented with the role as
follows:

```python
[
  [ "Charley", "si110", 1],
  [ "Mea", "si110", 0],
  [ "Hattie", "si110", 0],
  [ "Keziah", "si110", 0],
  [ "Rosa", "si106", 0],
  [ "Mea", "si106", 1],
  [ "Mairin", "si106", 0],
  [ "Zendel", "si106", 0],
  [ "Honie", "si106", 0],
  [ "Rosa", "si106", 0],
...
]
```

We could alter the `roster.py` program above to incorporate role as follows:

```python
for entry in json_data:

    name = entry[0]
    title = entry[1]
    role = entry[2]

    ...

    cur.execute('''INSERT OR REPLACE INTO Member
        (user_id, course_id, role) VALUES ( ?, ?, ? )''',
        ( user_id, course_id, role ) )
```

In a real system, we would probably build a `Role` table and make
the `role` column in `Member` a foreign key into the Role table
as follows:

```sql
DROP TABLE Member;

CREATE TABLE Member (
    user_id     INTEGER,
    course_id   INTEGER,
    role_id     INTEGER,
    PRIMARY KEY (user_id, course_id, role_id)
);

CREATE TABLE Role (
    id          INTEGER PRIMARY KEY,
    name        TEXT UNIQUE
);

INSERT INTO Role (id, name) VALUES (0, 'Student');
INSERT INTO Role (id, name) VALUES (1, 'Instructor');
```

Notice that because we declared the `id` column in the `Role` table
as a `PRIMARY KEY`, we _could_ omit it in the `INSERT` statement.
But we can also choose the `id` value as long as the value is not
already in the `id` column and does not violate the implied `UNIQUE`
constaint on primary keys.

