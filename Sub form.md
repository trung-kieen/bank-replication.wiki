https://www.youtube.com/watch?v=OXnKnPHay6k&list=PL6XbmwursK7ZdV_GE--If5JT6BmFTfBnS&index=4
Tạo data reader??
Gồm bảng chính và bảng phụ. Khi chọn hàng ngang ở bảng chính thì nó sẽ hiển thị thông tin của các vật tư liên quan tới đầu 1 thôi 
https://www.youtube.com/watch?v=RNyr1Dybt54&list=PL6XbmwursK7ZdV_GE--If5JT6BmFTfBnS&index=8
Ta làm việc với phiếu nhập rồi chọn thì hiển thị ra chi tiết phiếu nhập tương ứng 
![Pasted image 20240422054719](media/Pasted%20image%2020240422054719.png)

Nhân viên chỉ đóng vai trò view => để tiếp kiệm chi phí ta không tạo các câu lệnh update 
![Pasted image 20240422054710](media/Pasted%20image%2020240422054710.png)


![Pasted image 20240422054819](media/Pasted%20image%2020240422054819.png)


Chỉnh lại colum type thành combobox rồi biding source bởi một binding source để chọn danh sách
![Pasted image 20240514144451](media/Pasted%20image%2020240514144451.png)

Các mối liên hệ như nhân viên chọn họ tên => hiển thị cột mã nhân viên tương ứng 
![Pasted image 20240515083225](media/Pasted%20image%2020240515083225.png)
Làm sao để mối quan hệ hiện thị grid view kết nối với nhau 
Chọn đường liên kết key
![Pasted image 20240515083434](media/Pasted%20image%2020240515083434.png)
Chọn mối quan hệ giữa 2 bảng
![Pasted image 20240515083500](media/Pasted%20image%2020240515083500.png)


![Pasted image 20240515084207](media/Pasted%20image%2020240515084207.png)

Lúc này binding source của ctpn có thể hiện datamember là fk
![Pasted image 20240515084453](media/Pasted%20image%2020240515084453.png)


![Pasted image 20240515085156](media/Pasted%20image%2020240515085156.png)

![Pasted image 20240515085225](media/Pasted%20image%2020240515085225.png)


HOTEN này liên kết mới mã nv của bds nhiếu nhập   
Vì bind này chỉ đóng góp hiển thị dữ liệu cho mã nhân viên của phiếu nhập đó nếu mà mã nhân viên thay đổi khi chọn cột khác thì binding source cũng phải hiển thị họ tên nhân viên thay đổi tương ứng 
![Pasted image 20240515085452](media/Pasted%20image%2020240515085452.png)


Khóa lại cho một số trường hợp không cho người dụng nhập liệu trực tiếp 
![Pasted image 20240515091332](media/Pasted%20image%2020240515091332.png)

Có thể sử dụng toolstripmenu để thêm các thao tác cho sub form

Tạo form với DataLayoutControl giống với LayoutControl để tạo form nhanh nhưng mà đối tượng này có hỗ trợ cho các dữ liệu có databinding 

[Layout control winform devexpress](Layout%20control%20winform%20devexpress.md)



