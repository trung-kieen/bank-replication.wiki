If you have two separate stored procedures (SPs) running from different jobs, and you want to combine their results into a single result set, you can follow these steps:
**Create a Temporary Table or Table Variable**:

- In each SP, insert the results into a temporary table or a table variable.

```sql
-- IN SP1
CREATE TABLE #TempResults (ID INT, Name VARCHAR(50), Value INT);
INSERT INTO #TempResults (ID, Name, Value)
SELECT ID, Name, Value FROM YourTable WHERE Condition1;

-- In SP2
CREATE TABLE #TempResults (ID INT, Name VARCHAR(50), Value INT);
INSERT INTO #TempResults (ID, Name, Value)
SELECT ID, Name, Value FROM YourTable WHERE Condition2;
```

**Combine the Results**:

- After both SPs have executed, combine the results from the temporary tables or table variables.
- You can use a `UNION` or `UNION ALL` operation to merge the results:

```sql
SELECT 'SP1' AS Source, ID, Name, Value FROM #TempResults
UNION ALL
SELECT 'SP2' AS Source, ID, Name, Value FROM #TempResults;
```

**Clean Up**:

- Don’t forget to drop the temporary table or table variable at the end of your process:
    
    SQL
    
    ```sql
    DROP TABLE #TempResults;
    ```

**UNION (Remove Duplicates)**
**UNION ALL (Include All Rows)**
![Pasted image 20240414005437](media/Pasted%20image%2020240414005437.png)

# Credit 
[sql server - Run stored procedures in parallel - Database Administrators Stack Exchange](https://dba.stackexchange.com/questions/173265/run-stored-procedures-in-parallel)