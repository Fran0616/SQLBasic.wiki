Welcome to the SQLBasic wiki!

Data Manipulation Language DML
=
SELECT Statement
=
The SELECT statement return column from the provided table in the result set. The given query will fetch all column and records (rows) from the movie table 
```
SELECT *
FROM Movies;
```
WHERE Clause 
=
The WHERE Clause is used to filter records (rows) that match a certain condition. This given query will select all records where the pub_year equals 2017. 
```
SELECT title
FROM library
WHERE pub_year = 2018;
```
AND Operator 
=
The AND operator allows multiple condition to be combined. Records must match both conditions that are joined AND to be included in the result set. The given query will will match any car that is blue and made after 2014. 
```
SELECT model 
FROM cars
WHERE color = 'blue'
AND year > 2014;
```

AS Clause
=
Table and column can be aliased using the AS clause. This allow table and column to be specifically renamed in the returned clause. This allows column to be specifically renamed in the result set. The given query will return the result set with column for name renamed to movie_title.
```
SELECT name AS 'movie_title' 
FROM movies; 
```



