Dùng để rút gọn câu truy vấn với JOIN mà muốn SELECT và WHERE Cho bảng của mình
```sql
	WITH tk AS (
	SELECT SOTK, CMND, MACN, NGAYMOTK FROM LINK2.NGANHANG.dbo.TaiKhoan 
	WHERE (MACN = @macn OR (ISNULL(@macn, '') = '')) AND NGAYMOTK >= @tungay AND NGAYMOTK <= @denngay)
			
	SELECT SOTK, tk.CMND, HOTEN =  (HO + ' ' + TEN ), NGAYMOTK, DIACHI, PHAI,SODT, tk.MACN
	FROM  LINK2.NGANHANG.dbo.KhachHang kh 
	INNER JOIN tk
	ON tk.CMND = kh.CMND
```