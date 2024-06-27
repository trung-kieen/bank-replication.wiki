
Login kết nối với user của db này và user của db khác => login là 1 còn user là nhiều 
Phân quyền rồi viết sp 


Nhập vào chọn chi nhánh => biết được số phân mảnh => số chi nhánh 

![Pasted image 20240203132150](media/Pasted%20image%2020240203132150.png)
=> đăng nhập phải tự lấy thông tin của nhân viên vào 
![Pasted image 20240203132246](media/Pasted%20image%2020240203132246.png)
![Pasted image 20240203132256](media/Pasted%20image%2020240203132256.png)

Lưu thông tin nhóm và nhân viên để sử dụng cho phân quyền vào các form khác (được xem??, được sửa ?? )

![Pasted image 20240203132355](media/Pasted%20image%2020240203132355.png)



Tài khoản có quyền xem dữ liệu ở chi nhánh 2 dù ở chi nhánh 1
Người này không được đăng nhập vào lựa chọn chi nhánh 2 
Chỉnh được xem chứ không được xóa hay sửa 
![Pasted image 20240203132455](media/Pasted%20image%2020240203132455.png)



*Nhóm quyền chi nhánh*
![Pasted image 20240203132626](media/Pasted%20image%2020240203132626.png)
Chỉ được login vào chi nhánh của mình nếu login vào chi nhánh khác thì phải báo lỗi 

Người này được quyền thêm xóa sửa vào chi nhánh của mình 
Toàn quyền hoạt động với dữ liệu của mình  trong chi nhánh đó
Không xem dữ liệu của chi nhánh khác 


*Nhóm 3: nhân viên*
Quyền tương đối giống với với chi nhánh 
Không được tạo tài khoản => Không hiển thị form tạo tài khoản với người này 


![Pasted image 20240203132138](media/Pasted%20image%2020240203132138.png)

=> Tạo login và user với các role: database reader và database owner
Công ty và chi nhánh có quyền access admin thay đổi quyền vào cơ sở dữ liệu của của nhân viên và chi nhánh 
Công ty cần có cấp quyền để gọi sp để lấy số liệu báo cáo 

Nhóm server: nhóm sercurity để tạo người dùng 

Nhóm quyền trên database: chi nhánh và user có quyền owner trên database, công ty có quyền data reader 

Không có quyền owner trên db thì mặc định không có quyền chạy SP
# Phân tích với đề tài ngân hàng 
NGANHANG: có thể xem dữ liệu từ các chi nhánh => db_reader
có thể tạo tài khoản và phân quyền db_securityadmin, db_accessadmin,

CHINHANH: quyền làm việc trên chi nhánh đăng nhập 
=> db_owner  , security
tạo tài khoản và cấp quyền => db_securityadmin, db_accessadmin,


# Role explain 
Role on server 
![Pasted image 20240302094907](media/Pasted%20image%2020240302094907.png)
Role on database 
![Pasted image 20240302094939](media/Pasted%20image%2020240302094939.png)
# Tạo role 
security > role > database role 
![Pasted image 20240203134555](media/Pasted%20image%2020240203134555.png)

![Pasted image 20240203134532](media/Pasted%20image%2020240203134532.png)


Thêm role vào các quyền 
Chọn quyền -> chọn role gắn với quyền 
![Pasted image 20240203134732](media/Pasted%20image%2020240203134732.png)
Tạo user -> có trong bảng `sys.sysusers`
`sys.sysmembers`, `sys.syslogins`


```
select * FROM master.sys.sysusers;
```

```
select * FROM master.sys.syslogins;
```

Mỗi login trong server là duy nhất 
Tạo login -> Trong đó chọn user name 

![Pasted image 20240203135030](media/Pasted%20image%2020240203135030.png)


Login với user theo giá trị `sid` vậy từ login -> user name 

=> User name = mã nhân viên => Khóa 
Nhớ là login ứng với mỗi datatable sẽ tương ứng với một user trên đó 
=> với sid là khóa ngoại thì mối quan hệ là một login nhiều user (nhưng mà dùng khóa sid có vẻ giống mối quan hệ nhiều nhiều hơn).


Vậy khi tạo tiêu chuẩn vậy có thể gọi được dữ liệu của nhân viên 



```sql
SELECT  
 * 
FROM 
    sys.sysusers u
INNER JOIN sys.syslogins l 
	ON l.sid = u.sid;
			
```

VD tạo nhân viên nguyễn hà mã là 2 với role là công ty
![Pasted image 20240203135554](media/Pasted%20image%2020240203135554.png)

![Pasted image 20240203135617](media/Pasted%20image%2020240203135617.png)

Chọn security chọn quyền tạo người dùng khác 

=> Kiểm tra người dùng này khi sưa dữ liệu sẽ báo lỗi 

Vậy ta có người dùng 



Cấp role chạy sp

Thường thì owner dataabase có quyền chạy sp cho database 
![Pasted image 20240203141454](media/Pasted%20image%2020240203141454.png)


![Pasted image 20240302090929](media/Pasted%20image%2020240302090929.png)

![Pasted image 20240203141703](media/Pasted%20image%2020240203141703.png)

Để biết người dùng thuộc nhóm nào kiểm tra bảng `sys.members`
![Pasted image 20240203141957](media/Pasted%20image%2020240203141957.png)


![Pasted image 20240203142102](media/Pasted%20image%2020240203142102.png)
*Xác định số các chi nhánh trong form đăng nhập*
Video để lấy dữ liệu từ bảng để 
![Pasted image 20240203142359](media/Pasted%20image%2020240203142359.png)



![Pasted image 20240203142502](media/Pasted%20image%2020240203142502.png)


![Pasted image 20240203142655](media/Pasted%20image%2020240203142655.png)


Tên chi nhánh khác tra cứu ()
![Pasted image 20240203142906](media/Pasted%20image%2020240203142906.png)


Chỉnh publication property để đặt hiển thị tên chi nhánh dễ hiểu hơn 

![[Pasted image 20240203143100.png]

![Pasted image 20240203143137](media/Pasted%20image%2020240203143137.png)



Chạy thêm xóa sửa trong site của mình không đọc dữ liệu từ form khác 
![Pasted image 20240203145906](media/Pasted%20image%2020240203145906.png)


Form thực hiện chức đăng vào thẳng vào chế độ đăng nhập khi mới mở phần mềm => tự động click vào đăng nhập `performClick()`


LINK 1-> 2 là LINK 1 LINK 1->3 là LINK2 còn về site chủ là LINK0

