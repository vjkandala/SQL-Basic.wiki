
SQL Select Basics : 

http://www.sqlcourse2.com/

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

https://www.javatpoint.com/sql-nth-highest-salary