


![Pasted image 20240328063029](media/Pasted%20image%2020240328063029.png)

CURD 
[](https://www.youtube.com/watch?v=Ma_sgNYkMDs&ab_channel=DJOamen|How%20to%20Add,%20Save,%20Print%20and%20Delete%20Data%20from%20DataGridView%20in%20C#%20(youtube.com)]]
![Pasted image 20240428143056](media/Pasted%20image%2020240428143056.png)


Filter 
[](https://www.youtube.com/watch?v=m_K__V0rIz4&ab_channel=CoffeeCupDev|Using%20the%20DataTable%20RowFilter%20Property%20in%20C#%20(youtube.com)]]
![Pasted image 20240428142942](media/Pasted%20image%2020240428142942.png)




Create dataset and define object 
![Pasted image 20240428143207](media/Pasted%20image%2020240428143207.png)

# Config design command 
Change CommandText in file `*.Design.cs` (where Dataset is build for). 
![Pasted image 20240624215903](media/Pasted%20image%2020240624215903.png)

This design file will be overwrite when we rebuild project => we need to disable 
Avoid visual studio regenerate code => disable gen => custom config select query can be change 

How? 
Open project file in note pad 
![Pasted image 20240624220012](media/Pasted%20image%2020240624220012.png)

Set regen and design time to false 
![Pasted image 20240624220103](media/Pasted%20image%2020240624220103.png)

Why? we can custom filter for data set just on SELECT statement but not update, delete and add.  