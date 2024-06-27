[Executing Dynamic SQL Using sp_executesql | Database Journal](https://www.databasejournal.com/ms-sql/executing-dynamic-sql-using-sp-executesql/)
[[Transact-SQL) - SQL Server | Microsoft Learn](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-executesql-transact-sql?view=sql-server-ver16|sp_executesql (Transact-SQL) - SQL Server | Microsoft Learn]]

[How to arrange repeating code in a SQL Server stored procedure? - Stack Overflow](https://stackoverflow.com/questions/65349868/how-to-arrange-repeating-code-in-a-sql-server-stored-procedure)
[[youtube.com)](https://www.youtube.com/watch?v=j8tzGPYw7bM&ab_channel=LearnatKnowstar|SQL | Create and Execute Dynamic SQL Query | SQL Injection (youtube.com)]]

```sql
    DECLARE @Phase INT = 0

    SET @Sql = '
    CREATE PROCEDURE #ChangeClientIdSqlHelper(@Phase INT)
    AS
    BEGIN
        DECLARE @TableOfSqls TABLE (Id INT IDENTITY PRIMARY KEY, Part INT, Sql NVARCHAR(MAX))
        INSERT INTO @TableOfSqls VALUES (0, '''')
        INSERT INTO @TableOfSqls VALUES (0, ''TRUNCATE TABLE #Failure'')
        INSERT INTO @TableOfSqls VALUES (0, ''GO'')
        INSERT INTO @TableOfSqls VALUES (@Phase, '''')
        INSERT INTO @TableOfSqls VALUES (@Phase, ''USE ' + QUOTENAME(@dst) + ''')
        INSERT INTO @TableOfSqls VALUES (@Phase, ''SET XACT_ABORT ON'')
        INSERT INTO @TableOfSqls VALUES (0, ''IF EXISTS (SELECT 1 FROM #Failure) THROW 50000, ''''Skipped due to previous errors'''', 0'')
        INSERT INTO @TableOfSqls VALUES (0, ''INSERT INTO #Failure VALUES (0)'')
        INSERT INTO @TableOfSqls VALUES (0, '''')
        SELECT Part, Sql FROM @TableOfSqls ORDER BY Id
    END
    '
    EXEC(@Sql)
...
    SET @Phase = @Phase + 1
    INSERT INTO @TableOfSqls EXEC #ChangeClientIdSqlHelper @Phase
...
    SET @Phase = @Phase + 1
    INSERT INTO @TableOfSqls EXEC #ChangeClientIdSqlHelper @Phase
...
```

![[Pasted image 20240406053108.png]]

Other wise we can use  QUOTENAME for wrapper string 
![[Pasted image 20240406061315.png]]

![[Pasted image 20240406061720.png]]

To run 
![[Pasted image 20240406053125.png]]


We can use SP for this job, this expect  parameter is unicode 

For more [read this blog for detail](https://know-star.blogspot.com/2022/12/dynamic-sql-how-to-code-execute-and.html) 
# Use if case 
![[Pasted image 20240406052826.png]]


```sql
EXEC(@sql) AT linkedServer
```


## EXECUTE AT

[[Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/execute-transact-sql?view=sql-server-ver16|EXECUTE (Transact-SQL)]]

Allows dynamic SQL to run against a linked server. One of the parameters of the `EXECUTE` call is `AT`, which is designed to bypass the `OPENQUERY` and `OPENROWSET` restrictions. `EXECUTE (``<query>``) AT [<linked server>]` is dynamic SQL that can return any number of result sets from a remote server.

```sql
SELECT * 
    FROM OPENQUERY ([linkedserver], 
        'SELECT * FROM AdventureWorksLT.SalesLT.Customer');  
```

Execute a SELECT and pass two arguments
```sql 
EXECUTE ('SELECT TOP 10 * FROM AdventureWorksLT.SalesLT.Customer 
WHERE CustomerID = ? AND LastName = ?', 10, 'Garza') AT [linkedserver];
```
```sql
DECLARE @CustomerID AS INT
DECLARE @LastName AS VARCHAR(100)
SET @CustomerID = 10
SET @LastName = 'Garza'
EXECUTE ('SELECT TOP 10 * FROM AdventureWorksLT.SalesLT.Customer 
WHERE CustomerID = ? AND LastName = ?', @CustomerID, @LastName) AT [linkedserver];
```


# Otherwise we can use OPENQUERY 
[[Transact-SQL) - SQL Server | Microsoft Learn](https://learn.microsoft.com/en-us/sql/t-sql/functions/openquery-transact-sql?view=sql-server-ver16&redirectedfrom=MSDN|OPENQUERY (Transact-SQL) - SQL Server | Microsoft Learn]]
```
OPENQUERY ( linked_server ,'query' )  
```


```
UPDATE OPENQUERY (OracleSvr, 'SELECT name FROM joe.titles WHERE id = 101')   
SET name = 'ADifferentName';  
```