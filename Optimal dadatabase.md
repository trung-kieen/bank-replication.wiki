
# Tối ưu hóa phép chiếu
Nên dùng phép chọn và phép chiếu để loại bỏ các cột và dòng không cần thiết trước khi thực hiện phép chiếu (nhờ câu truy vấn lồng hoặc view)
# Khử phép kết 
![Pasted image 20240315233654](Media/Pasted%20image%2020240315233654.png)

Làm sao khử số phép kết trong SP sau? 
![Pasted image 20240315233738](Media/Pasted%20image%2020240315233738.png)

Cần lấy dữ liệu để in ra bảng điểm 
Vì bài toán ta xét việc viết SP để lấy dữ liệu bảng điểm cho một môn học 
Tên lớp của 50 người sẽ trùng nhau và không thay đổi => truy vấn riêng được 
Tên môn học sẽ trùng nhau => Không cần thiết 
=> Truy vấn riếng ở ngoài 
Truy vấn lớp theo mã lớp 
Truy vấn tên môn học theo mã môn học 
![Pasted image 20240315234101](Media/Pasted%20image%2020240315234101.png)

Chọn tên lớp thành cột riêng để hiện thị 

![Pasted image 20240315234144](Media/Pasted%20image%2020240315234144.png)

Viết truy vấn lồng hoặc viết view để select từ nó 
Lấy những cột và dòng cần thiết trong sinh viên và điểm rồi mới kết lại bằng phép toán join 



# Viết điều kiện cho mệnh đề where 
Viết lại như cột bên trái giúp giảm phép toán nhờ phép logic
![Pasted image 20240315234625](Media/Pasted%20image%2020240315234625.png)
Giao của hội và hội của giao => Rút gọn chỉ còn một mệnh đề P1
![Pasted image 20240315234839](Media/Pasted%20image%2020240315234839.png)

# Thứ tự viết các biến logic cho mệnh đề where
Đưa mệnh đề có xác suất sai cao hơn lên trước trong mệnh đề AND
Đưa mệnh đề có xác suất đúng cao hơn lên trước trong mệnh đề OR

# Sử dụng index
Tìm kiếm trên khóa chính => không cần index 
Nếu tìm kiếm trên field khác có thể sử index

![Pasted image 20240316000445](Media/Pasted%20image%2020240316000445.png)

Làm sao tạo index 
![Pasted image 20240316000503](Media/Pasted%20image%2020240316000503.png)

Mở lên => phải chuột => chọn liên quan tới index 
![Pasted image 20240316000513](Media/Pasted%20image%2020240316000513.png)

Với index ta có thể lấy dữ liệu sắp xếp theo mã lớp giống order by  nhưng ta không phải lấy dữ liệu rồi mới sort lại. Nhờ index ta lấy được dữ liệu đã sắp xếp không cần phải sort.
![Pasted image 20240316001136](Media/Pasted%20image%2020240316001136.png)
![Pasted image 20240316000707](Media/Pasted%20image%2020240316000707.png)

Order by không sử dụng quick sort nhưng nếu đổ dữ liệu lên ngôn ngữ lập trình rồi quick sort sẽ tiếp kiệm thời gian hơn.



# Một số chiến lược tối ưu khác 
Chú ý: đọc kỹ phần 2.4
![Pasted image 20240316002411](Media/Pasted%20image%2020240316002411.png)

Sử dụng các kiểu join khác như hash or merge 

Sử dụng forceseek cho các toán tử like hoặc in 


# Tối ưu trên các phân mảnh 
![Pasted image 20240316010308](Media/Pasted%20image%2020240316010308.png)

Việc thực hiện SP này tuần tự làm việc trên 2 server 
![Pasted image 20240316010403](Media/Pasted%20image%2020240316010403.png)

=> Tạo 2 SP thực hiện đồng thời => Đưa SP thứ 2 vào cùng 1 job
![Pasted image 20240316010533](Media/Pasted%20image%2020240316010533.png)
(Job: dùng chạy song song, chạy tự động như việc backup)
=> Yêu cầu dịch vụ agent

![Pasted image 20240316011109](Media/Pasted%20image%2020240316011109.png)

*Cách tạo job* 
Tạo cú pháp động (yêu cầu tham số)
![Pasted image 20240316011122](Media/Pasted%20image%2020240316011122.png)
Cần 4 nháy để tạo thành nháy rào 
![Pasted image 20240316011152](Media/Pasted%20image%2020240316011152.png)
Cần tạo danh sách các job phân biệt => kiểm tra xóa job cũ rồi mới tạo job mới 
![Pasted image 20240316011256](Media/Pasted%20image%2020240316011256.png)
3 Lệnh tạo job:
- Đặt tên cho job
- Đưa job vào server dựa vào biến cục bộ servername 
- Tạo step (một job nhiều step - lệnh)
Tạo đây quan trọng là @command phải truyền câu lệnh @STR1
Cho lệnh vào job thì lệnh này sẽ được chạy trước nên lệnh thực hiện trên LINK1 được thực hiện tách biệt với lệnh chạy trong job
![Pasted image 20240316011637](Media/Pasted%20image%2020240316011637.png)

Nếu cần lấy kết quả trả về từ 2 câu lệnh SP này thì phải làm sao khi 2 tập dữ liệu chạy độc lập?



