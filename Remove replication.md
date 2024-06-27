1. Drop all subscriptions that are configured for the replication.
2. Drop all publications that are configured for the replication.
3. Drop the distributor that is configured for the replication.

## Drop a merge subscription
To drop a push subscription, run the following script at Publisher:
```sql
USE < **Publication database name** >
GO
EXEC sp_dropmergesubscription @publication = N'<Publication name>', @subscriber = N'<Publisher server name>', @subscriber_db = N'<Subscription database name>', @subscription_type = N'push'
```
Run the following script at the Subscriber:
```sql
USE < **Subscription database name** >
GO
EXEC sp_dropmergepullsubscription @publication = N'<Publication name>', @publisher = N'<Publisher server name>', @publisher_db = N'<Publisher database name>'
```
Run the following script at Publisher:
```sql
USE < **Publication database name** >
GO
EXEC sp_dropmergesubscription @subscription_type = N'pull', @publication = N'<Publication name>', @subscriber = N'<Subscriber server name>', @subscriber_db = N'<Subscription database name>'
```

## Drop the publications