## Visualizing mail data

Up to this point in the book, you have become quite familiar with our
_mbox-short.txt_ and _mbox.txt_ data
files. Now it is time to take our analysis of email data to the next
level.

In the real world, sometimes you have to pull down mail data from
servers. That might take quite some time and the data might be
inconsistent, error-filled, and need a lot of cleanup or adjustment. In
this section, we work with an application that is the most complex so
far and pull down nearly a gigabyte of data and visualize it.

![A Word Cloud from the Sakai Developer List](height=3.5in@./images/wordcloud)

You can download this application from:

[https://www.py4e.com/code3/gmane.zip](https://www.py4e.com/code3/gmane.zip)

We will be using data from a free email list archiving service that was called
_gmane_ - the service has since been shut down and for the purposes of this
course, a partial archive has been kept
at [http://mbox.dr-chuck.net](http://mbox.dr-chuck.net).
The gmane service was very popular with open
source projects because it provided a nice searchable archive of their
email activity.

[http://mbox.dr-chuck.net/export.php](http://mbox.dr-chuck.net/export.php)

When the Sakai email data was spidered using this software, it produced
nearly a Gigabyte of data and took a number of runs on several days. The
file _README.txt_ in the above ZIP may have instructions
as to how you can download a pre-spidered copy of the
_content.sqlite_ file for a majority of the Sakai email
corpus so you don't have to spider for five days just to run the
programs. If you download the pre-spidered content, you should still run
the spidering process to catch up with more recent messages.

The first step is to spider the repository. The base URL is
hard-coded in the _gmane.py_ and is hard-coded to the
Sakai developer list. You can spider another repository by changing that
base url. Make sure to delete the _content.sqlite_ file
if you switch the base url.

The _gmane.py_ file operates as a responsible caching
spider in that it runs slowly and retrieves one mail message per second
so as to avoid getting throttled. It stores all of its data in
a database and can be interrupted and restarted as often as needed. It
may take many hours to pull all the data down. So you may need to
restart several times.

Here is a run of _gmane.py_ retrieving the last five
messages of the Sakai developer list:

```text
How many messages:10
http://mbox.dr-chuck.net/sakai.devel/51410/51411 9460
    nealcaidin@sakaifoundation.org 2013-04-05 re: [building ...
http://mbox.dr-chuck.net/sakai.devel/51411/51412 3379
    samuelgutierrezjimenez@gmail.com 2013-04-06 re: [building ...
http://mbox.dr-chuck.net/sakai.devel/51412/51413 9903
    da1@vt.edu 2013-04-05 [building sakai] melete 2.9 oracle ...
http://mbox.dr-chuck.net/sakai.devel/51413/51414 349265
    m.shedid@elraed-it.com 2013-04-07 [building sakai] ...
http://mbox.dr-chuck.net/sakai.devel/51414/51415 3481
    samuelgutierrezjimenez@gmail.com 2013-04-07 re: ...
http://mbox.dr-chuck.net/sakai.devel/51415/51416 0

Does not start with From
```

The program scans _content.sqlite_ from one up to the
first message number not already spidered and starts spidering at that
message. It continues spidering until it has spidered the desired number
of messages or it reaches a page that does not appear to be a properly
formatted message.

Sometimes the repository is missing a message. Perhaps
administrators can delete messages or perhaps they get lost. If your
spider stops, and it seems it has hit a missing message, go into the
SQLite Manager and add a row with the missing id leaving all the other
fields blank and restart _gmane.py_. This will unstick
the spidering process and allow it to continue. These empty messages
will be ignored in the next phase of the process.

One nice thing is that once you have spidered all of the messages and
have them in _content.sqlite_, you can run
_gmane.py_ again to get new messages as they are sent to
the list.

The _content.sqlite_ data is pretty raw, with an
inefficient data model, and not compressed. This is intentional as it
allows you to look at _content.sqlite_ in the SQLite
Manager to debug problems with the spidering process. It would be a bad
idea to run any queries against this database, as they would be quite
slow.

The second process is to run the program _gmodel.py_.
This program reads the raw data from _content.sqlite_ and
produces a cleaned-up and well-modeled version of the data in the file
_index.sqlite_. This file will be much smaller (often 10X
smaller) than _content.sqlite_ because it also compresses
the header and body text.

Each time _gmodel.py_ runs it deletes and rebuilds
_index.sqlite_, allowing you to adjust its parameters and
edit the mapping tables in _content.sqlite_ to tweak the
data cleaning process. This is a sample run of
_gmodel.py_. It prints a line out each time 250 mail
messages are processed so you can see some progress happening, as this
program may run for a while processing nearly a Gigabyte of mail data.

```python
Loaded allsenders 1588 and mapping 28 dns mapping 1
1 2005-12-08T23:34:30-06:00 ggolden22@mac.com
251 2005-12-22T10:03:20-08:00 tpamsler@ucdavis.edu
501 2006-01-12T11:17:34-05:00 lance@indiana.edu
751 2006-01-24T11:13:28-08:00 vrajgopalan@ucmerced.edu
...
```

The _gmodel.py_ program handles a number of data cleaning
tasks.

Domain names are truncated to two levels for .com, .org, .edu, and .net.
Other domain names are truncated to three levels. So si.umich.edu
becomes umich.edu and caret.cam.ac.uk becomes cam.ac.uk. Email addresses
are also forced to lower case, and some of the @gmane.org address like
the following

```text
arwhyte-63aXycvo3TyHXe+LvDLADg@public.gmane.org
```

are converted to the real address whenever there is a matching real
email address elsewhere in the message corpus.

In the _mapping.sqlite_ database there are two tables
that allow you to map both domain names and individual email addresses
that change over the lifetime of the email list. For example, Steve
Githens used the following email addresses as he changed jobs over the
life of the Sakai developer list:

```text
s-githens@northwestern.edu
sgithens@cam.ac.uk
swgithen@mtu.edu
```

We can add two entries to the Mapping table in
_mapping.sqlite_ so _gmodel.py_ will map
all three to one address:

```text
s-githens@northwestern.edu ->  swgithen@mtu.edu
sgithens@cam.ac.uk -> swgithen@mtu.edu
```

You can also make similar entries in the DNSMapping table if there are
multiple DNS names you want mapped to a single DNS. The following
mapping was added to the Sakai data:

```text
iupui.edu -> indiana.edu
```

so all the accounts from the various Indiana University campuses are
tracked together.

You can rerun the _gmodel.py_ over and over as you look
at the data, and add mappings to make the data cleaner and cleaner. When
you are done, you will have a nicely indexed version of the email in
_index.sqlite_. This is the file to use to do data
analysis. With this file, data analysis will be really quick.

The first, simplest data analysis is to determine "who sent the most
mail?" and "which organization sent the most mail"? This is done using
_gbasic.py_:

```text
How many to dump? 5
Loaded messages= 51330 subjects= 25033 senders= 1584

Top 5 Email list participants
steve.swinsburg@gmail.com 2657
azeckoski@unicon.net 1742
ieb@tfd.co.uk 1591
csev@umich.edu 1304
david.horwitz@uct.ac.za 1184

Top 5 Email list organizations
gmail.com 7339
umich.edu 6243
uct.ac.za 2451
indiana.edu 2258
unicon.net 2055
```

Note how much more quickly _gbasic.py_ runs compared to
_gmane.py_ or even _gmodel.py_. They are
all working on the same data, but _gbasic.py_ is using
the compressed and normalized data in _index.sqlite_. If
you have a lot of data to manage, a multistep process like the one in
this application may take a little longer to develop, but will save you
a lot of time when you really start to explore and visualize your data.

You can produce a simple visualization of the word frequency in the
subject lines in the file _gword.py_:

```text
Range of counts: 33229 129
Output written to gword.js
```

This produces the file _gword.js_ which you can visualize
using _gword.htm_ to produce a word cloud similar to the
one at the beginning of this section.

A second visualization is produced by _gline.py_. It
computes email participation by organizations over time.

```text
Loaded messages= 51330 senders= 1584
Top 10 Oranizations
['gmail.com', 'umich.edu', 'uct.ac.za', 'indiana.edu',
'unicon.net', 'tfd.co.uk', 'berkeley.edu', 'longsight.com',
'stanford.edu', 'ox.ac.uk']
Output written to gline.js
```

Its output is written to _gline.js_ which is visualized
using _gline.htm_.

![Sakai Mail Activity by Organization](./images/mailorg)

This is a relatively complex and sophisticated application and has
features to do some real data retrieval, cleaning, and visualization.
