Creating indices *after* importing the data is much more performant than creating them before inserting the data.

You can run sql statements from the command-line, such as: `sqlite3 street.db "select count(*) from polyline"`

You can get information about the tables and indices in a database by querying the `sqlite_master` table, such as `sqlite3 address.db "select * from sqlite_master"`

For a detailed breakdown of a sqlite3 database you can download a tool called `sqlite3_analyzer` from [here](http://www.sqlite.org/download.html)