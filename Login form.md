# Credit 
[Cơ Sở Dữ Liệu Phân Tán | Tạo Form Đăng Nhập - YouTube](https://www.youtube.com/watch?v=MroBj_J-zKU&list=PLkPVg51dQOyYQc-jkT9BOEooS2IsaNWyH&index=18)

![Pasted image 20240316205620](media/Pasted%20image%2020240316205620.png)
# SQL prerequisite 
Create view to get all subscriber (exclusive the last subscriber to query data) 
This table have two column: name (meaning for user understand) and server name (persistence for use in connection)

![Pasted image 20240316205923](media/Pasted%20image%2020240316205923.png)
[get_subscriber](https://youtu.be/5MLDYrsdd0o?si=4bFX2Vsbn5XE2Rxc&t=5528)
SP lay thong tin nhan vien

- input: loginname , password 
- output: manv, hoten, nhom
(loginname  => username with this login name is the same value with manv for further query => use loginame is tha manv)
[2024 02 03 14 14 12 P2 Phân Quyền (youtube.com)](youtube.com))
How to apply them? 
Go to publication => agent and push to subscriber 

Thay đổi tiêu đề của subscription 
![Pasted image 20240320050345](media/Pasted%20image%2020240320050345.png)
Chạy view này trên `NGANHANG`
![Pasted image 20240320050613](media/Pasted%20image%2020240320050613.png)
Handle submit
![Pasted image 20240320050840](media/Pasted%20image%2020240320050840.png)

Handle load form
![Pasted image 20240320053736](media/Pasted%20image%2020240320053736.png)
![Pasted image 20240320053649](media/Pasted%20image%2020240320053649.png)
![Pasted image 20240320053632](media/Pasted%20image%2020240320053632.png)

Change global variable follow change this subscribers
![Pasted image 20240320060842](media/Pasted%20image%2020240320060842.png)
*Nút đăng nhập*
- Kiểm tra kết nối thành công hay không
- 
![Pasted image 20240320062442](media/Pasted%20image%2020240320062442.png)
# Winform design 

First create [Project design](Project%20design.md) for main form then create this login form 



Create a form name `frmDangNhap`
![Pasted image 20240305193132](media/Pasted%20image%2020240305193132.png)

## What data require into this form? 
- Combobox (chi nhanh cmbChiNhanh) => contain selection for subscriber name (and then get server name perspective)
- Loginname input (tai khoan txtLogin) 
- Password (mat khau txtPass) input type txt 
- Login button(Dang nhap)
- Exit button(thoat)

## Action handle login
When login success this form will set data for the `frmMain` (the parent class form that create this form):
- Ma nhan vien
- Ho ten
- Ten nhom
Set those data to a strip status (toolstripstatus)

# How request login with login and user name implement 
In `Program.cs` we have a connection string 

![Pasted image 20240305193328](media/Pasted%20image%2020240305193328.png)
Connection in this photo is window authorize
If use sql server connection => login and password (useid, password)
![Pasted image 20240305193401](media/Pasted%20image%2020240305193401.png)

# Global scoop rule our action
We also hold a global variable bindingsource danh sach phan manh
![Pasted image 20240305193637](media/Pasted%20image%2020240305193637.png)

Data source will look like this 
![Pasted image 20240305193728](media/Pasted%20image%2020240305193728.png)

We also hold formMain object in global scoop
![Pasted image 20240305194132](media/Pasted%20image%2020240305194132.png)

Combo box will get data source form this view 
![Pasted image 20240306011536](media/Pasted%20image%2020240306011536.png)

# When load this data in to combo box?
Base on event form load 
![Pasted image 20240306011754](media/Pasted%20image%2020240306011754.png)
Oke let drive into when this code do!!!

Load event will use a method KetNoi_CSDLGOC (ket noi co so du lieu goc) 
This method is same with method to connect database in main program 
![Pasted image 20240306011934](media/Pasted%20image%2020240306011934.png)
Connection will disconnected after open 5-10 seconds and we try to query sql when connection is close will raise error.

Method use a private property to represent connection to publisher (this property is different with the one in `Program.cs` because it is private so it belong to this form class)
![Pasted image 20240306011955](media/Pasted%20image%2020240306011955.png)
![Pasted image 20240306013144](media/Pasted%20image%2020240306013144.png)
How we implement this module  `LayDSPM`?
We need to read data from `view` table `Get_Subscribes`
![Pasted image 20240306013334](media/Pasted%20image%2020240306013334.png)
So will execute command with connection and data return into data adapter object
![Pasted image 20240306014001](media/Pasted%20image%2020240306014001.png)
Data adapter from view will put data into data table
![Pasted image 20240306014114](media/Pasted%20image%2020240306014114.png)
Then data return will set to global variable of program
Also we display this into combo box of `frmDangNhap`
![Pasted image 20240306014305](media/Pasted%20image%2020240306014305.png)
## Why we use pointer `frmChinh`?
![Pasted image 20240305194156](media/Pasted%20image%2020240305194156.png)
Why? 
We able to set data in formMain from other form because this form have a pointer in global scoop
![Pasted image 20240316204728](media/Pasted%20image%2020240316204728.png)

