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

# Simple filtering of numeric values

`SELECT * FROM films WHERE budget > 10000;`

`SELECT  * FROM films WHERE release_year = 2016 ;`

`SELECT * FROM films WHERE language = 'French';`

# WHERE AND

`SELECT title FROM films WHERE release_year > 1994 AND release_year < 2000;`

`SELECT title, release_year FROM films WHERE language = 'Spanish' AND release_year < 2000 ;`

`SELECT * FROM films WHERE language = 'Spanish' AND release_year > 2000 ;`

`SELECT * FROM films WHERE language = 'Spanish' AND release_year > 2000 AND release_year < 2010;`

# WHERE AND OR

`SELECT title FROM films WHERE release_year = 1994 OR release_year = 2000;`

`SELECT title FROM films WHERE (release_year = 1994 OR release_year = 1995) AND (certification = 'PG' OR certification = 'R');`

`SELECT title, release_year FROM films WHERE release_year >= 1990 OR release_year < 2000 ;`

`SELECT title, release_year FROM films WHERE (release_year >= 1990 AND release_year < 2000) AND (language = 'French' OR language = 'Spanish') ;`

`SELECT title, release_year FROM films WHERE (release_year >= 1990 AND release_year < 2000) AND (language = 'French' OR language = 'Spanish') AND Gross > 2000000; `




