[Merge Replication - SQL Server | Microsoft Learn](https://learn.microsoft.com/en-us/sql/relational-databases/replication/merge/merge-replication?view=sql-server-ver16)
Merge replication is typically used in server-to-client environments. Merge replication is appropriate in any of the following situations:

- Multiple Subscribers might update the same data at various times and propagate those changes to the Publisher and to other Subscribers.
    
- Subscribers need to receive data, make changes offline, and later synchronize changes with the Publisher and other Subscribers