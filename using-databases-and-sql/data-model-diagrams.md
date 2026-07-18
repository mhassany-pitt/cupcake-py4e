## Data model diagrams

While our `Track` and `Artist` database design is simple
with just two tables and a single
one-to-many relationship, these data models can get complicated quickly
and are easier to understand if we can make a graphical representation
of our data model.

![A Verbose One-to-Many Data Model](height=1.5in@./images/one-to-many-verbose)

While there are many graphical representations of data models, we will use
one of the "classic" approaches, called "Crow's Foot Diagrams" as shown in Figure .
Each table is shown as a box with the name of the table and its columns. Then where there
is a relationship between two tables a line is drawn connecting the tables with
a notation added to the end of each line indicating the nature of the relationship.

<https://en.wikipedia.org/wiki/Entity-relationship_model>

In this case, "many" tracks can be associated with each artist. So the track end
is shown with the crow's foot spread out indicating it is the" "many" end. The
artist end is shown with a vertical like that indicates "one". There will be "many"
artists in general, but the important aspect is that for each artist there will be
many tracks. And each of those artists may be associated with multiple tracks.

You will note that the column that holds the _foreign_key_ like `artist_id` is on
the "many" end and the _primary key_ is at the "one" end.

Since the pattern of foreign and primary key placement is so consistent and
follows the "many" and "one" ends of the lines, we never include
either the primary or foreign key columns in our diagram of the data model
as shown in the second diagram as shown in Figure .
The columns are thought of as "implementation detail" to capture the nature of
the relationship details and not an essential part of the data being modeled.

![A Succinct One-to-Many Data Model](height=1.5in@./images/one-to-many)

