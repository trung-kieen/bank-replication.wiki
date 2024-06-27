From replication db class

Select data in join from selection field from 2 table 
Use isnull(Something, 0)
![Pasted image 20240504234020](media/Pasted%20image%2020240504234020.png)
![Pasted image 20240504234300](media/Pasted%20image%2020240504234300.png)
Truy vấn dữ liệu lên bảng tạm A, B
Tiếp tục xử lý dữ liệu từ bảng tạm này để đưa  vào bảng tạm AB



Return data pass throw SP to SP with cusor 
If have OUTPUT in SP parameter this para will treat as reference else treat as pass parameter by value

`@SoCacPX` will treat as param pass by reference 
`@Maloi` will have value is integer of `return` statement

(khi khai báo các tham số ở định nghĩa của SP có hậu tối OUTPUT thì khi exec gọi SP đấy param vẫn phải có hậu tố OUTPUT)
![Pasted image 20240504235339](media/Pasted%20image%2020240504235339.png)



![Pasted image 20240504235805](media/Pasted%20image%2020240504235805.png)