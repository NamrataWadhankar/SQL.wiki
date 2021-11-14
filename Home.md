### Introduction to SQL
`SELECT name FROM people;`

# Onboarding Multi-step Exercises
`SELECT 'DataCamp <3 SQL' AS result;`

# SELECTING  Single Columns
`SELECT name, birthdate FROM people;`

`SELECT * FROM people;`

`SELECT * FROM people LIMIT 10;`

`SELECT title FROM films;`

`SELECT DISTINCT country FROM films;`

# Learning COUNT function

`SELECT COUNT(birthdate) FROM people;`

`SELECT COUNT(DISTINCT birthdate)FROM people;`

`SELECT COUNT(*) FROM people;`

# Filtering Data with WHERE
__Operators__

 1. = equal
 2. <> not equal or != not equal
 3. < less than
 4. '>' greater than
 5. <= less than or equal to
 6. '>=' greater than or equal to

`SELECT title FROM films WHERE title = 'Metropolis';`

`SELECT title FROM films WHERE release_year > 2000;`

