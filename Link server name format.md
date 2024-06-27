```sql
[LinkedServer].[Database].[dbo].[Table]
```

```sql
 [server\instance].database.owner.tablename
```


![Pasted image 20240409062700](media/Pasted%20image%2020240409062700.png)
The next option “Rpc” is  
used to allow remote procedures calls “from” the linked server


- You may get error "Server '_myserver_' is not configured for RPC." for that you will not need to enable RPC with the commands given below:

> exec sp_serveroption @server='myserver', @optname='rpc', @optvalue='true'  
> exec sp_serveroption @server='myserver', @optname='rpc out', @optvalue='true'

- Before you call EXECUTE with a character string, validate the character string. Never execute a command constructed from user input that has not been validated. For more information, see [SQL Injection](http://msdn.microsoft.com/en-us/library/ms161953.aspx).

- If you have a named instance you will probably need to use sp_addlnkedserver as follows to create the linked server name without a slash.  So the linked server is referenced as "SQL2005", but this will connect to instance "SERVER1\SQL2005".

> EXEC sp_addlinkedserver @server='SQL2005', @srvproduct='', @provider='SQLNCLI', @datasrc='SERVER1\SQL2005'