Create project with dev express with C#
![Pasted image 20240306095247](media/Pasted%20image%2020240306095247.png)

Rename `form1` => `formMain`

# Create riborn 

![Pasted image 20240306095332](media/Pasted%20image%2020240306095332.png)
![Pasted image 20240306095345](media/Pasted%20image%2020240306095345.png)

![Pasted image 20240306095354](media/Pasted%20image%2020240306095354.png)

![Pasted image 20240306095403](media/Pasted%20image%2020240306095403.png)
Default Group with have visible false 
![Pasted image 20240306095528](media/Pasted%20image%2020240306095528.png)

Some feature will disable by the role of current user 

# Interact with form dang nhap

[Example how to ribbon control open new form](https://www.youtube.com/watch?v=mAAmIB57eVM)
[Ribbon form](https://www.youtube.com/watch?v=_SNcoEpz_eE)
This `frmMain` will contain `frmDangNhap` 
When login all ribbon in main form will unvisible

![Pasted image 20240306101115](media/Pasted%20image%2020240306101115.png)
Name and text will set `MANV` for further develop
![Pasted image 20240306100502](media/Pasted%20image%2020240306100502.png)
Bind `XtraTabbedMdiManager`
![Pasted image 20240306100900](media/Pasted%20image%2020240306100900.png)

Now our form have a icon like this mean this form will contain other form 
![Pasted image 20240306101008](media/Pasted%20image%2020240306101008.png)
## Ribbon action 
![Pasted image 20240306101421](media/Pasted%20image%2020240306101421.png)
Avoid user click this button more than one 
=> Check this form is exist => just active , else create 
![Pasted image 20240306101538](media/Pasted%20image%2020240306101538.png)

Set `frmDangNhap` parent is `this` pointer (which is point to `frmMain`)
![Pasted image 20240306101617](media/Pasted%20image%2020240306101617.png)

Implement of check `frmDangNhap` exist 

![Pasted image 20240305192649](media/Pasted%20image%2020240305192649.png)





# Business logic 
Khi login rồi thì chỉ hiện tạo tài khoản và đăng xuất chứ không hiện đăng nhập nữa 
Enable and disable một số button
Logout biểu diễn như login mà có hỏi muốn đăng xuất không ? 
Các button khác thực hiện kiểm tra tồn tại và gán mdi 
