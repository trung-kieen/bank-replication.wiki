

[Beginners guide to accessing SQL Server through C# - CodeProject](https://www.codeproject.com/Articles/4416/Beginners-guide-to-accessing-SQL-Server-through-C)

```C#
try
{
    SqlDataReader myReader = null;
    SqlCommand    myCommand = new SqlCommand("select * from table", 
                                             myConnection);
    myReader = myCommand.ExecuteReader();
    while(myReader.Read())
    {
        Console.WriteLine(myReader["Column1"].ToString());
        Console.WriteLine(myReader["Column2"].ToString());
    }
}
catch (Exception e)
{
    Console.WriteLine
```



[Using C# to Connect to and Query from a SQL Database - CodeProject](https://www.codeproject.com/Articles/837599/Using-Csharp-to-connect-to-and-query-from-a-SQL-da)
[How to Connect SQL Database to your C# Program - Beginner's Tutorial - CodeProject](https://www.codeproject.com/articles/823854/how-to-connect-sql-database-to-your-csharp-program)
[Method to retrieve the value of just one cell - Stack Overflow](https://stackoverflow.com/questions/5794529/how-to-use-executereader-method-to-retrieve-the-value-of-just-one-cell|c#%20-%20How%20to%20use%20executeReader()



Data return is data reader 
![Pasted image 20240320052943](media/Pasted%20image%2020240320052943.png)

Data return is data table
![Pasted image 20240320052855](media/Pasted%20image%2020240320052855.png)



# Read only 
Query that not have any return value
![Pasted image 20240306200953](media/Pasted%20image%2020240306200953.png)





# Single value return
Run and add handle for error and return null 
![Pasted image 20240306202928](media/Pasted%20image%2020240306202928.png)
![Pasted image 20240325052110](media/Pasted%20image%2020240325052110.png)


Use method `Read` to read by column, to make process until end put it in condition of while 
`GetString` `GetInt32` for get data by column number 
# Read data and return data table
Update query and no return data 
*Table value  return*
When we have return value is table we put them in a data table object
![Pasted image 20240306203039](media/Pasted%20image%2020240306203039.png)

