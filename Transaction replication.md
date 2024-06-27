
Service require for distrobute
![Pasted image 20240130225511](Media/Pasted%20image%2020240130225511.png)


Truy vấn SQL ghi vào các biến để kiểm tra lỗi và số dòng trả về trong biến hệ thống

```
@@ERROR =0
```


```
@@ROWCOUNT 

```

Có thể can thiệp thay đổi giá trị của biến này 
```
SET ROWCOUNT 2
```


# Logic chạy của sp
Chạy query trên site hiện tại (không chỉ rõ site/link)
# Cách tạo sp 

Execute để lưu sp vào site 
Tạo và chạy debug ở site con kiểm tra hoạt động 
=> Lưu vào trong SP ở site chủ 
=> Xóa sp cũ ở site con (tránh conflict ) 
=> Đẩy về các site con 
Thêm sp vào trong article được đẩy lên 
Ariticle -> Subscriber -> property -> tab thứ 2 -> thêm vào sp vào article được chọn 
=> Chạy snapshot agent (status) để để lên các site con

# Sửa sp
Sửa với `altar SP` ở site chủ => chạy 
=> Chạy snapshot agent cho publication
(Dữ liệu 2 chiều, code đẩy 1 chiều duy nhất từ site chủ về các site con)
# Kiểm tra sự trong suốt phân tán 
Chạy sp ở các site khác nhau kết quả như nhau 
=> Không cần chỉ rõ chạy ở site nào => Đạt được trong suốt phân tán 

```sql 

ALTER PROCEDURE sp_TIM_NV(
-- TEN KHOA, MALOP, HOTEN
    @MaSo NVARCHAR (15)

)
AS
BEGIN

			

-- If exist 
-- Kiem tra sinh vien co o site hien tai chua (site 1)
 
 -- Else
-- Time kiem ma lop tren site chu (LINK0)

END;

/*
-- Call by exercute keyword 
EXECUTE uspFindProducts 
    @name = 'Trek';
-- Other way
EXEC uspFindProducts 100;
*/



			
```

my queris without test in real database 
```sql
  

CREATE PROCEDURE sp_timlop (

    @MALOP nvarchar(15),

) AS

DECLARE @TENLOP AS NVARCHAR(15)

,

DECLARE @SISO AS INT

-- Computable from table sinhvien => COUNT

  
  

BEGIN

  

    -- IF Exist in local site

    IF (EXISTS( SELECT *

    FROM LINK0.QLSV_TC.dbo.LOP

    WHERE  MALOP = @MALOP))

BEGIN

  

        SET @TENLOP = TENLOP(

        SELECT *

        FROM LINK0.QLSV_TC.dbo.LOP

        WHERE MALOP = @MALOP

        )

        SET @SISO = (SELECT COUNT(*)

        FROM LINK0.QLSV_TC.dbo.SINHVIEN

        WHERE MALOP = @TENLOP)

  

        SELECT TENLOP = @TENLOP, SISO = @SISO

  

    END

ELSE

BEGIN

  

        IF (EXISTS( SELECT *

        FROM LOP

        WHERE  MALOP = @MALOP))

  
  

BEGIN

  
  

            SET @TENLOP = TENLOP(

            SELECT *

            FROM LOP

            WHERE MALOP = @MALOP

            )

            SET @SISO = (SELECT COUNT(*)

            FROM SINHVIEN

            WHERE MALOP = @TENLOP)

  

            SELECT TENLOP = @TENLOP, SISO = @SISO

  

        END

    ELSE

    BEGIN

        raiseerror
        ('Ma lop khong co', 16, 1)

    END
END

END;
-- test case need to check 

-- 1: in CNTT,

-- 2: in CNTT not input student

-- 3: in VT,

-- 4: in VT not input student

-- 5: not in both of these class

```