Welcome to the SQLBasic wiki!

More of the cheat sheet can be found [here](https://www.codecademy.com/learn/learn-sql/modules/learn-sql-queries/cheatsheet)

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


BETWEEN Operator 
=
The BETWEEN operator can be used to filer by a range of values. The range of values can be text, numbers, or data set. The given query will match any movies made between the years 1980 and 1990 inclusive. 
```
SELECT *
FROM movie
WHERE year BETWEEN 1980 ADN 1990; 
```

Solmaris Condominium Group – Exercises  
=
This file can be located [here](https://github.com/Fran0616/SQLBasic/blob/main/SQLExamPractice.accdb)

1. List the owner number, last name, and first name of every condo owner (Owner)
```
SELECT OwnerNum, LastName, FirstName
FROM Owner;
```
2. List the complete location table (all rows and all columns) (Location) 
```
SELECT * 
FROM Location;
```
3. List the last name and first name of every owner located in Lewiston   (Owner)
```
SELECT LastName, FirstName
FROM Owner
WHERE City = 'Lewiston';
```
4. List the last name and first name of every owner not located in Lewiston  (Owner)
```
SELECT LastName, FirstName
FROM Owner
WHERE City <> 'Lewiston';
```
5. List the location number and unit number for every condo whose square footage is equal to or less than 1084 feet  (CondoUnit)
```
SELECT LocationNum, UnitNum
FROM CondoUnit
WHERE SqrFt <=1084;
```
6. List the location number and unit number for every condo with three bedrooms  ((CondoUnit)
```
SELECT LocationNum, UnitNum
FROM CondoUnit
WHERE Bdrms = 3;
```
7. List the unit number for every condo with three bedrooms that is located in location number 1  (CondoUnit)
```
SELECT UnitNum
FROM CondoUnit
WHERE Bdrms = 3
AND LocationNum = 1;
```
8. List the location number and unit number for each condo whose condo fees are between $200 and $300 per month   (CondoUnit)
```
SELECT LocationNUm, UnitNum
FROM CondoUnit
WHERE CONDOFee BETWEEN 200 AND 300;
```
9. List the unit ;number for every condo in location 2 whose monthly condo free is less than $200   (CondoUnit)
```
SELECT UnitNum
FROM CondoUnit
WHERE LocationNum = 2
AND CondoFee < 200;
```
10. Labor is billed at the rate of $35 per hour.  List the condo ID, category number, estimated hours, and estimated labor cost for every service request. To obtain the estimated labor cost, multiply the estimated hours by 35. Use the column name “EstimatedCost” for the estimated labor cost   (ServiceRequest) 
```
SELECT  CondoID, CategoryNum, EstHours,
35 * EstHours AS EstimateLaborCost
FROM ServiceRequest;
```
