## Create table
Create two tables with one-to-one relationship
```sql
create table car (
	id BIGSERIAL NOT NULL PRIMARY KEY,
	make VARCHAR(100) NOT NULL,
	model VARCHAR(100) NOT NULL,
	price NUMERIC(8,2) NOT NULL
);

create table person (
    id BIGSERIAL NOT NULL PRIMARY KEY,
	first_name VARCHAR(50) NOT NULL,
	last_name VARCHAR(50) NOT NULL,
	gender VARCHAR(50)NOT NULL ,
	date_of_birth DATE NOT NULL,
	country_of_birth VARCHAR(50) NOT NULL,
	email VARCHAR(150),
	car_id BIGINT REFERENCES car(id),
	UNIQUE(email),
	UNIQUE(car_id)
);
```
## Modify table
Add/remove a new constraint to the table's column, all values in the column 'email' must be unique, in fact, we are adding a unique index with the name 'unique_email' 
```sql
ALTER TABLE person ADD CONSTRAINT unique_email UNIQUE(email);
ALTER TABLE person DROP CONSTRAINT unique_email;
```

Create a unique constraint and let Postgres set the name of the constraint
```sql
ALTER TABLE person ADD CONSTRAINT UNIQUE(email);
```
Add constraint, restrict the number of possible values in the column.
```sql
ALTER TABLE person ADD CONSTRAINT gender_constraint CHECK (gender IN ('Male', 'Female'));
```
## Remove table
```sql
DROP TABLE person;
```
