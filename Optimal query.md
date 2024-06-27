https://youtu.be/N8x1zEUG-vk?si=1m3Kk4wydErpGt35&t=3903
# Start with filtered dataset 

# Use temp table and CTEs 
Organize query in a filtered dataset but isolation data => Focus on specific logic, reduce select statement 
# Don't repeat yourself 
Not repeated code [Avoid repeative chunk code dynamic query](Avoid%20repeative%20chunk%20code%20dynamic%20query.md)
# Use indexes 
Base on situation use cluster index or non cluster index 
If order in some way we can use index for this instead of use `ORDER BY`


# Lọc dữ liệu cần lấy trước khi JOIN 
Lấy thông tin bằng cách kết bảng phiếu nhập và vật tư thì ta lọc dữ liệu theo nhân viên ở phiếu nhập rồi mới JOIN lại với bảng vật tư làm cho truy vấn tăng tốc độ 

![Pasted image 20240407000520](media/Pasted%20image%2020240407000520.png)


# Example in one db
![Pasted image 20240416014600](media/Pasted%20image%2020240416014600.png)


# Other type of join 
Với các phép join bình thường sẽ gọi là nested join, ngoài ra có merge join và hash join tối ưu hơn cho các bảng dữ liệu lớn và không join theo index/ key
  ![Pasted image 20240422051925](media/Pasted%20image%2020240422051925.png) 
  Nếu 2 cột join với nhau được đánh index rồi thì merge joins tối ưu nhất 
  ![Pasted image 20240422051949](media/Pasted%20image%2020240422051949.png)
  Cách quét các record dựa vào index sẽ nhanh hơn nhưng có thể bỏ sót một số dòng.  ![Pasted image 20240422051713](media/Pasted%20image%2020240422051713.png)


Tăng số CPU thực hiện 

![Pasted image 20240422052159](media/Pasted%20image%2020240422052159.png)

Hạn chế Disctinct và order by 

Hạn chế dùng hàm trong điều kiện WHERE 
![Pasted image 20240422052306](media/Pasted%20image%2020240422052306.png)

Việc lấy thông tin nhân viên bằng cách scan trên từng record xem mã nhân viên đó có tồn tại dưới dạng khóa ngoại ở bảng đặt hàng không là không tối ưu và ta gọi đó là câu truy vấn con tương quan.

![Pasted image 20240422053707](media/Pasted%20image%2020240422053707.png)
Giải pháp sử dụng toán tử in hoặc LIKE để tìm kiếm nhưng mà giải chạy theo cơ chế SEEK 
![Pasted image 20240422054022](media/Pasted%20image%2020240422054022.png)



```sql
CREATE INDEX ix_value ON test2 (value) USING BTREE;
```