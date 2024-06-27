Dùng để nhập dữ liệu như nhập điểm 

![Pasted image 20240316012859](Media/Pasted%20image%2020240316012859.png)

Chức năng tự động tính
![Pasted image 20240316021530](Media/Pasted%20image%2020240316021530.png)
Form interaction: 
Nhập xong => tự động tính => readonly
Thay đổi dữ liệu => tự động tính lại dữ liệu
=> Có nút lệnh ghi lại tất cả các cột và hàng của data table => có SP nhận một bảng hoàn chỉnh

- SP lấy dữ liệu 
- SP update dữ liệu

Nút tải => Tải dữ liệu
Nút nhập => Cho phép sử dữ liệu 

Làm sao đẩy 1 datatable vào SP? 
*Xây dựng sp lấy dữ liệu*
Data source lấy dữ liệu về từ SP (giống như lấy từ table)

Nếu SP có bảng ảo => không hiện thị các cột => phải tải các cột này như thế nào ???
![Pasted image 20240316015757](Media/Pasted%20image%2020240316015757.png)
Sau khi kéo SP vào grid
SP cần 2 tham số => cần dùng lệnh fill để điền 2 tham số (Nút tải dữ liệu)

![Pasted image 20240316020003](Media/Pasted%20image%2020240316020003.png)

Nút nhập điểm 
![Pasted image 20240316020100](Media/Pasted%20image%2020240316020100.png)


*Xây dựng sp update dữ liệu*
Cập nhập 3 cột còn lại khi trùng Mã sinh viên và họ tên 
![Pasted image 20240316015138](Media/Pasted%20image%2020240316015138.png)
Cần định nghĩa kiểu TYPE_DANGKY cho datatable 
![Pasted image 20240316015224](Media/Pasted%20image%2020240316015224.png)

![Pasted image 20240316015235](Media/Pasted%20image%2020240316015235.png)

Ta phải readonly dữ liệu nhập vào 
![Pasted image 20240316015342](Media/Pasted%20image%2020240316015342.png)
Sử dụng merge để update data table 
![Pasted image 20240316015402](Media/Pasted%20image%2020240316015402.png)
Thực chất việc insert này thường ít xảy ra 
![Pasted image 20240316015448](Media/Pasted%20image%2020240316015448.png)


Vì cấu trúc bảng ta xem không giống với bảng dữ liệu lưu trong SQL 
=> Tạo datatable tạm khớp với kiểu (TYPE trong sql) mà ta định nghĩa trong SP 
![Pasted image 20240316020554](Media/Pasted%20image%2020240316020554.png)
Định nghĩa parameter là type DANG_KY => đưa datatable vào parameter

![Pasted image 20240316020835](Media/Pasted%20image%2020240316020835.png)

Nhớ ép kiểu 
![Pasted image 20240316020959](Media/Pasted%20image%2020240316020959.png)

Nhớ try catch cho đoạn câu lệnh này và dùng Msgbox để thông báo kết quả 

