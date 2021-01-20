
SQL Select Basics : 

http://www.sqlcourse2.com/

Difference between IN and LIKE
https://beginner-sql-tutorial.com/sql-like-in-operators.htm


https://stackoverflow.com/questions/3114393/fetching-top-5-records-of-maximum-salary/3114414

SELECT id, usrname, salary
FROM yourtable
ORDER BY salary DESC
LIMIT 5

https://chartio.com/learn/databases/how-to-find-duplicate-values-in-a-sql-table/

SELECT username, email, COUNT(*)
FROM users
GROUP BY username, email
HAVING COUNT(*) > 1

https://www.javatpoint.com/sql-nth-highest-salary --- rowNum < 3

https://www.w3schools.com/sql/sql_join_inner.asp - Joins 

* Inner Join - Only Matching Elements will be displayed 
* Left Outer Join - List all the left side table and matching rows on the right table 
* Right Outer Join - List all the right side table and matching rows on the left table
* Full Join - List all rows from right and left even though there is match or not 