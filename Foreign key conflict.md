
Vì tài khoản là phân hoạch và có khóa ngoại với cột cmnd của khách hàng nên việc 
INSERT INTO đối với database phân mảnh sẽ báo lỗi vì vi phạm khóa ngoại không tồn tại (mã cmnd của khách hàng ở chi nhánh khác) => Ta dùng dataset với tài khoản của chi nhánh gốc hoặc là sử lệnh insert command lên chi nhánh gốc để quá trình kiểm tra khóa ngoại không bị cản trở
![[Pasted image 20240516064640.png]]

Tắt regen cho file dataset này [[Dataset]] để việc thay đổi tên LINK server ở đầu có tác dụng