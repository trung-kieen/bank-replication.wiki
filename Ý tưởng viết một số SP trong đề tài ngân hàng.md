Trả về 1 nếu tìm thấy ở phân mảnh hiện tại 
Trả về 2 nếu tìm thấy ở phân mảnh còn lại 
Trả về 0 nếu không tìm thấy

# Danh sach nhan vien 
Lấy theo điều kiện

TrangThaiXoa = 0
# Chuyển nhân viên
```
SET XACT_ABORT ON;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

```
BEGIN TRY
	BEGIN TRAN
```
Nếu phân mảnh kia chứa nhân viên này rồi thì chỉ cần chuyển trạng thái 
Nếu phân mảnh kia chưa có nhân viên này thì phải copy dữ liệu


Nhớ cast manv sang dạng CHAR để kiểm tra 
Xóa login của nhân viên 

# Report chi tiết phiếu nhập 
Với phân quyền công ty thì lấy dữ liệu của 2 mảnh gộp lại 
Chiếu các cột cần lấy dữ liệu trên phân mảnh hiện tại rồi union all với phân mảnh LINK1 
Với phân quyền còn lại thì lấy dữ liệu của một chi nhánh thôi
# Report tổng hợp nhập xuất trong khoảng thời gian ngày 
```
WHERE NGAY BETWEEN @NGAYBD AND @NGAYKT
```
Chuyển kết quả vào từng bảng tạm riêng 
Rồi full join nhập xuất lại với điều kiện cùng ngày => tổng nhập, tỉ lệ nhập, tổng xuất và tỉ lệ xuất
Theo ngày 

Lấy giá trị mặt định (tham số thứ 2) nếu như giá trị  nhận được là NULL 
```
SELECT
ISNULL(PN.NGAY, PX.NGAY) AS NGAY, --
ISNULL(PN.NHAP, 0) AS NHAP,
```
SET NO COUNT ON ? 


# Tạo nhân viên 
Kiểm tra login bị được chọn bị trùng 
Kiểm tra nhân viên đã có login name (1 nhân viên chỉ được có 1 login name)


Role Process admin ?? 



