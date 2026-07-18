## Building a OpenStreetMap from geocoded data

In this project, we are using the OpenStreetMap geocoding API to clean up some
user-entered geographic locations of university names and then placing
the data on an actual OpenStreetMap.

![An OpenStreetMap](./images/openstreet-map)

To get started, download the application from:

[www.py4e.com/code3/opengeo.zip](http://www.py4e.com/code3/opengeo.zip)

The first problem to solve is that these geocoding APIs are
rate-limited to a certain number of requests per day. If you have a lot
of data, you might need to stop and restart the lookup process several
times. So we break the problem into two phases.

In the first phase we take our input "survey" data in the file
_where.data_ and read it one line at a time, and retrieve
the geocoded information from Google and store it in a database
_geodata.sqlite_. Before we use the geocoding API for
each user-entered location, we simply check to see if we already have
the data for that particular line of input. The database is functioning
as a local "cache" of our geocoding data to make sure we never ask
Google for the same data twice.

You can restart the process at any time by removing the file
_geodata.sqlite_.

Run the _geoload.py_ program. This program will read the
input lines in _where.data_ and for each line check to
see if it is already in the database. If we don't have the data for the
location, it will call the geocoding API to retrieve the data and store
it in the database.

Here is a sample run after there is already some data in the database:

```bash
Found in database AGH University of Science and Technology

Found in database Academy of Fine Arts Warsaw Poland

Found in database American University in Cairo

Found in database Arizona State University

Found in database Athens Information Technology

Retrieving https://py4e-data.dr-chuck.net/
   opengeo?q=BITS+Pilani
Retrieved 794 characters {"type":"FeatureColl

Retrieving https://py4e-data.dr-chuck.net/
   opengeo?q=Babcock+University
Retrieved 760 characters {"type":"FeatureColl

Retrieving https://py4e-data.dr-chuck.net/
   opengeo?q=Banaras+Hindu+University
Retrieved 866 characters {"type":"FeatureColl
...
```

The first five locations are already in the database and so they are
skipped. The program scans to the point where it finds new locations and
starts retrieving them.

The _geoload.py_ program can be stopped at any time, and
there is a counter that you can use to limit the number of calls to the
geocoding API for each run. Given that the _where.data_
only has a few hundred data items, you should not run into the daily
rate limit, but if you had more data it might take several runs over
several days to get your database to have all of the geocoded data for
your input.

Once you have some data loaded into _geodata.sqlite_, you
can visualize the data using the _geodump.py_ program.
This program reads the database and writes the file
_where.js_ with the location, latitude, and longitude in
the form of executable JavaScript code.

A run of the _geodump.py_ program is as follows:

```bash
AGH University of Science and Technology, Czarnowiejska,
Czarna Wieś, Krowodrza, Kraków, Lesser Poland
Voivodeship, 31-126, Poland 50.0657 19.91895

Academy of Fine Arts, Krakowskie Przedmieście,
Northern Śródmieście, Śródmieście, Warsaw, Masovian
Voivodeship, 00-046, Poland 52.239 21.0155
...
260 lines were written to where.js
Open the where.html file in a web browser to view the data.
```

The file _where.html_ consists of HTML and JavaScript to
visualize a Google map. It reads the most recent data in
_where.js_ to get the data to be visualized. Here is the
format of the _where.js_ file:

```js
myData = [
[50.0657,19.91895,
'AGH University of Science and Technology, Czarnowiejska,
Czarna Wieś, Krowodrza, Kraków, Lesser Poland
Voivodeship, 31-126, Poland '],
[52.239,21.0155,
'Academy of Fine Arts, Krakowskie Przedmieściee,
Śródmieście Północne, Śródmieście, Warsaw,
Masovian Voivodeship, 00-046, Poland'],
   ...
];
```

This is a JavaScript variable that contains a list of lists. The syntax
for JavaScript list constants is very similar to Python, so the syntax
should be familiar to you.

Simply open _where.html_ in a browser to see the
locations. You can hover over each map pin to find the location that the
geocoding API returned for the user-entered input. If you cannot see any
data when you open the _where.html_ file, you might want
to check the JavaScript or developer console for your browser.

