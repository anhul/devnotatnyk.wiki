## psql commands
Connect to Postgres server with psql using host, port and username
```
psql -h localhost -p 5432 -U postgres
```
## Commands in psql mode
```
\l - list available databases
\c test - connect to the database "test"
\d - list tables (and other structures) in the database
\d person - show the table "person" details
\dt - list tables only
\i 'C:/Users/myuser/psql/person.sql' - execute sql file (for Windows use forward slash)
\x - activate/deactivate expanded display in case records are not fit into the current display
```