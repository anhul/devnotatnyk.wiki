## Insert data
```sql
INSERT INTO person (first_name, last_name, gender, date_of_birth) VALUES ('Kate', 'Cross', 'Female', DATE '1993-03-23');
```
## Update data
```sql
UPDATE person SET date_of_birth = DATE '1998-03-05', email = 'yettie@gmail.com' WHERE id = 6;
```
## Remove data
Delete all records from the table
```sql
DELETE FROM person;
```
Deleting a specific record
```sql
DELETE FROM person WHERE id = 5;
```