```sql 

SET XACT_ABORT ON
```
[Image source](https://medium.com/nerd-for-tech/transactions-in-distributed-systems-b5ceea869d7d)
![[Pasted image 20240409005731.png]]



```sql
BEGIN TRANSACTION
-- Do something change

ROLLBACK
```

```sql
BEGIN TRANSACTION

-- DO SOME THING 
COMMIT TRANSACTION -- OR COMMIT WORK 
```



See [explain](https://www.mssqltips.com/sqlservertip/2977/demonstrations-of-transaction-isolation-levels-in-sql-server/)
```
SET TRANSACTION ISOLATION LEVEL
    { READ UNCOMMITTED
    | READ COMMITTED
    | REPEATABLE READ
    | SNAPSHOT
    | SERIALIZABLE
    }
```
```
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED
```

Check current isolation level 
```
DBCC USEROPTIONS
```


```sql
Use AdventureWorks;
go
Begin TRAN
Declare @phone nvarchar(25)
Select @phone = phone From Person.Contact Where ContactID = 5
-- Consider a CPU intensive operation here before Committing the transaction
-- For achieving time concurrency in this example:
Waitfor Delay '00:00:10'
IF @phone is null
Update Person.Contact SET Phone = '500 555-0132' Where ContactID = 5
COMMIT TRAN
```

Example usage of  distribute transaction 

```
BEGIN TRANSACTION
UPDATE amount = amount - 100 IN bankAccounts WHERE accountNr = 1
UPDATE amount = amount + 100 IN someRemoteDatabaseAtSomeOtherBank.bankAccounts WHERE accountNr = 2
COMMIT
```



```
BEGIN DISTRIBUTED { TRAN | TRANSACTION }
     [ transaction_name | @tran_name_variable ]
[ ; ]
```

Transaction-level snapshot isolation [does not support](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/begin-distributed-transaction-transact-sql?view=sql-server-ver16) distributed transactions.

```sql
USE AdventureWorks2022;
GO
BEGIN DISTRIBUTED TRANSACTION;
-- Delete candidate from local instance.
DELETE AdventureWorks2022.HumanResources.JobCandidate
    WHERE JobCandidateID = 13;
-- Delete candidate from remote instance.
DELETE RemoteServer.AdventureWorks2022.HumanResources.JobCandidate
    WHERE JobCandidateID = 13;
COMMIT TRANSACTION;
GO
```
- [[Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/begin-transaction-transact-sql?view=sql-server-ver16|BEGIN TRANSACTION (Transact-SQL)]]
- [[Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/commit-transaction-transact-sql?view=sql-server-ver16|COMMIT TRANSACTION (Transact-SQL)]]
- [[Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/commit-work-transact-sql?view=sql-server-ver16|COMMIT WORK (Transact-SQL)]]
- [[Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/rollback-transaction-transact-sql?view=sql-server-ver16|ROLLBACK TRANSACTION (Transact-SQL)]]
- [[Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/rollback-work-transact-sql?view=sql-server-ver16|ROLLBACK WORK (Transact-SQL)]]
- [[Transact-SQL)](https://learn.microsoft.com/en-us/sql/t-sql/language-elements/save-transaction-transact-sql?view=sql-server-ver16|SAVE TRANSACTION (Transact-SQL)]]


Within the Microsoft platform, all distributed transactions are controlled by the Microsoft Distributed Transaction Coordinator (MSDTC). The Distributed Transaction Coordinator talks to the application using transactions such as SQL Server, custom .NET applications and so on.


For this question lets assume there are two servers, **ServerA** and **ServerB**, and there is a linked server setup on **ServerA** to **ServerB**. Let's also assume I have [`REMOTE_PROC_TRANSACTIONS`](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-remote-proc-transactions-transact-sql?view=sql-server-ver15) set to `ON` for both servers.

![[Pasted image 20240409011015.png]]

For this question lets assume there are two servers, **ServerA** and **ServerB**, and there is a linked server setup on **ServerA** to **ServerB**. Let's also assume I have [`REMOTE_PROC_TRANSACTIONS`](https://learn.microsoft.com/en-us/sql/t-sql/statements/set-remote-proc-transactions-transact-sql?view=sql-server-ver15) set to `ON` for both servers.