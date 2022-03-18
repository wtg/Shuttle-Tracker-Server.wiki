Before setting up an instance of the server, it is important to properly create a database for the server's persistent records such as announcements and milestones. Without a non-default database, the database will be difficult to manage and reset if necessary upon any changes to its configuration. 

To create a new database, first switch to your postgres user and start psql:
```
su - postgres
psql
```

Then create the new database and verify that it exists:

```
CREATE DATABASE shuttle_tracker; 
\l
```

Once the database is created, the server will do the rest. If, for whatever reason, the name of the database used by the server needs to be changed, the name can be found in configure.swift, when database information is retrieved:

`database: "shuttle_tracker"`