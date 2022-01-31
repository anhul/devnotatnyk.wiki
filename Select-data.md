## Select data
### Simple selects
```sql
-- Select all columns from the table
SELECT * FROM person;

-- Select specified columns
SELECT id, first_name, last_name FROM person;

-- Select and order ascending/descending
SELECT id, first_name, country_of_birth FROM person ORDER BY country_of_birth, first_name ASC;
SELECT id, first_name, country_of_birth FROM person ORDER BY country_of_birth, first_name DESC;

-- Select and remove duplicated values
 SELECT DISTINCT country_of_birth FROM person ORDER BY country_of_birth ASC;

-- Select a limited number of records
-- Select first 5 records
SELECT * FROM person LIMIT 5; (psql syntax)
SELECT * FROM person FETCH FIRST 5 ROWS ONLY; (pure sql syntax)
-- Skip the first 3 rows and select the next 4 only
SELECT * FROM person OFFSET 3 LIMIT 4;
```

### Select conditionally
```sql
SELECT * FROM person WHERE gender = 'Female' AND (country_of_birth = 'France' OR country_of_birth = 'Germany');
-- IN operator for simplicity
SELECT * FROM person WHERE gender = 'Female' AND country_of_birth IN ('France', 'Germany');
-- Select and filter by range of values
SELECT * FROM person WHERE date_of_birth BETWEEN DATE '2000-01-01' AND '2010-01-01';

-- Select when matching string pattern
SELECT * FROM person WHERE email LIKE '%@google%'; (% any number of characters)
SELECT * FROM person WHERE email LIKE '_______@google%'; (each underscore stands for single character)
SELECT * FROM person WHERE email ILIKE '%@GOOGLE%'; (ignore case)
```
Statements to test comparison operators
```sql
SELECT 1 = 1;
SELECT 1 > 1;
SELECT 1 <= 1;
SELECT 1 <> 1; (not equal)
SELECT 'A' = 'B';
```
### Group and select
```sql
-- Group by values in the column and count the number of records in the groups
 SELECT country_of_birth, COUNT(*) FROM person GROUP BY country_of_birth;
 SELECT country_of_birth, COUNT(*) FROM person GROUP BY country_of_birth HAVING COUNT(*) > 100;
```
### Joins
```sql
-- Inner join: joins only records in tables connected by foreign keys. 
SELECT * FROM person JOIN car ON person.car_id = car.id;
SELECT person.first_name, person.last_name, person.car_id, car.id, car.make, car.model, car.price FROM person JOIN car ON person.car_id = car.id;

-- Left join: joins all records from the first table with records from the second table connected with the first one with foreing keys
SELECT person.first_name, person.last_name, person.car_id, car.id, car.make, car.model, car.price FROM person LEFT JOIN car ON person.car_id = car.id;
-- Filter records that do not have relation to car
SELECT * FROM person LEFT JOIN car ON person.car_id = car.id WHERE car.* IS NULL;

-- Right join:
SELECT person.first_name, person.last_name, person.car_id, car.id, car.make, car.model, car.price FROM person RIGHT JOIN car ON person.car_id = car.id; 

-- Full join:
SELECT person.first_name, person.last_name, person.car_id, car.id, car.make, car.model, car.price FROM person FULL JOIN car ON person.car_id = car.id;
```

### Timestamps
```sql
-- Getting timestaps
SELECT NOW();
SELECT NOW()::DATE;
SELECT NOW()::TIME;

-- Add/substruct time interval
SELECT NOW() + INTERVAL '10 DAYS';  returns timestamp
SELECT (NOW() + INTERVAL '10 DAYS')::DATE; returns date

-- Extract time field from timestamp
SELECT EXTRACT (YEAR FROM NOW());
```

### Applying aggregation functions
```sql
-- Get max, min, average value of the column
SELECT MAX(price) FROM car;
SELECT MIN(price) FROM car;
SELECT AVG(price) FROM car;
SELECT ROUND(AVG(price),2) FROM car;

-- Sum values from column
SELECT SUM(price) FROM car;
```

### Other selections
```sql
-- Arithmetic operations and renaming the column
SELECT make, model, price, price - price * 0.20 AS price_discount FROM car;

-- Select and set default value in case null is found
SELECT COALESCE(email, 'Email not provided') FROM person;

-- Copy to .csv
\copy (SELECT * FROM person LEFT JOIN car ON person.car_id = car.id) TO 'C:/Users/huliiand/psql/results.csv' DELIMITER ',' CSV HEADER;
```

