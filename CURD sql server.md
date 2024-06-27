[Beginners guide to accessing SQL Server through C# - CodeProject](https://www.codeproject.com/Articles/4416/Beginners-guide-to-accessing-SQL-Server-through-C)

Duplicate with [Query process](Query%20process)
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

