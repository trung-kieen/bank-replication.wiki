Yêu cầu phải tạo các [1.7 Create link server](1.%20environment/1.7%20Create%20link%20server.md)
Viết storage procedure cho server gốc rồi đẩy các server con. Khi đó mỗi thi các site con có thay đổi dữ liệu nó truyền thay đổi đó tới site chủ và nhờ site chủ cập nhật thay đổi lên các site con khác.


![Pasted image 20240124170505](Media/Pasted%20image%2020240124170505.png)


Vd: kiểm tra mã nhân viên có tồn tại không 
![Pasted image 20240124171121](Media/Pasted%20image%2020240124171121.png)

SP sau khi đẩy về site con sẽ có thông tin như này 
![Pasted image 20240124171739](Media/Pasted%20image%2020240124171739.png)

Để đồng bộ thì ta sẽ muốn tại các site còn LINK hiểu là linked server kết nối tới site chủ vậy thì khi viết SP ở site chủ chỉ cần dùng chung LINK thì khi đẩy về các site con các site con sẽ hoạt động ổn



Thêm SP vào các site con 
![Pasted image 20240124171203](Media/Pasted%20image%2020240124171203.png)



![Pasted image 20240124171323](Media/Pasted%20image%2020240124171323.png)


Đồng bộ hóa nhờ dịch vụ snapshot agent 
![Pasted image 20240124171411](Media/Pasted%20image%2020240124171411.png)

![Pasted image 20240124171505](Media/Pasted%20image%2020240124171505.png)



