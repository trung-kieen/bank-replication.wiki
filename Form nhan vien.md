https://youtu.be/Orh63xOaFS0?si=-6O7DpEIfamNP6aL&t=6330

![Pasted image 20240325061039](media/Pasted%20image%2020240325061039.png)


Để tạo cái thanh này thì cần bar manager 
![Pasted image 20240325061106](media/Pasted%20image%2020240325061106.png)

Có thể phải chuột barmanger để sử dụng lại trong các form khác
![Pasted image 20240325061151](media/Pasted%20image%2020240325061151.png)

Kéo barmanager vào trong form 

Tiếp tục thêm các button vào trong 
![Pasted image 20240325061255](media/Pasted%20image%2020240325061255.png)


Dùng control panel để chứa label và combox được tạo 
![Pasted image 20240325061840](media/Pasted%20image%2020240325061840.png)


Tạo  grid control chứa thông tin nhân viên

Sử dụng gridview của dev express 
![Pasted image 20240325062858](media/Pasted%20image%2020240325062858.png)

![Pasted image 20240326084202](media/Pasted%20image%2020240326084202.png)

Gridview của devexpress sẽ giúp ta tạo đối tượng table adapter 
Dự liệu được gán vào binding source 
![Pasted image 20240325063021](media/Pasted%20image%2020240325063021.png)


Còn tạo thêm binding navigator
Nhưng mà ta sẽ xóa nó để tự làm 
![Pasted image 20240325063235](media/Pasted%20image%2020240325063235.png)


Sửa lại tên chính tả cho dễ nhìn 
![Pasted image 20240325063504](media/Pasted%20image%2020240325063504.png)


Đổi tên bindingSource => bds


Ta cần đưa cho grid này gần vào panel 
![Pasted image 20240325063621](media/Pasted%20image%2020240325063621.png)

Chọn thuộc tính là khu vực bên trên 
![Pasted image 20240325063743](media/Pasted%20image%2020240325063743.png)

Nhưng mà ta muốn nó hiện thị rõ ràng hơn => Chọn grid => Phải chuột => Run designer 
![Pasted image 20240325063942](media/Pasted%20image%2020240325063942.png)

![Pasted image 20240325064100](media/Pasted%20image%2020240325064100.png)
? Điểm khác biệt giữa lấy data set trong cơ sở dữ liệu phân tán và cơ sở dữ liệu tập trung
Xóa rowguid id vì not null và ta không thể sửa hay thêm nó mà hệ thống phân tán mới có quyền (nút xóa là cái thứ 3 chứ không phải cái dữa)
![Pasted image 20240325064509](media/Pasted%20image%2020240325064509.png)



Tạo phần form để thêm xóa  sửa ? 
=> Tạo panel control bao phủ  
Tạo thuộc tính fill cho panel để phủ phần còn lại 
![Pasted image 20240325074925](media/Pasted%20image%2020240325074925.png)

Tự kết nối data source với dataset? 
![Pasted image 20240326065502](media/Pasted%20image%2020240326065502.png)
![Pasted image 20240326065600](media/Pasted%20image%2020240326065600.png)

![Pasted image 20240326065610](media/Pasted%20image%2020240326065610.png)

![Pasted image 20240326070653](media/Pasted%20image%2020240326070653.png)
[Chi tiết cách kéo từng column trong form](https://youtu.be/Orh63xOaFS0?si=vpJEjA7wGdhZQhmr&t=6849)


Chọn là text box rồi kéo vô 
![Pasted image 20240325075131](media/Pasted%20image%2020240325075131.png)
Tương tự nhưng mà ngày sinh nên là text edit (dev express) vì cho phép null dữ liệu
![Pasted image 20240325075211](media/Pasted%20image%2020240325075211.png)

Lương là số => text edit : comma separate , convert to int, 

Tạo comma separate  vào property => display format  chỉnh formatString = n0 với 0 là không số lẻ sau dấu phẩy và có dấu phẩy phân cách hàng ngàng.

![Pasted image 20240325075747](media/Pasted%20image%2020240325075747.png)

Làm tương tự với edit format để cho khi hiển thị có dấu phẩy nhưng dữ liệu trên bộ nhớ không có dấu phẩy 
![Pasted image 20240325080132](media/Pasted%20image%2020240325080132.png)

Nhớ khóa không cho edit như chi nhánh 


Nhớ xóa với khóa ngoại cần không có giá trị ở bảng đó nếu không thì không cho xóa  
Vậy làm sao xác định nhân viên có trong 3 bảng phiếu nhập, phiếu xuất,  đặt hàng => Dùng thuộc tính count data relation  nếu nó là 3, 2, 1 => đã làm phiếu nhập => không cho xóa 
(ở trong bảng nhân viên có 3 bảng khác) nếu ta chọn vào dòng nhân viên mã số 1 => trên bảng có có bảng phiếu nhập của nhân viên có mã số một bằng thuộc tính count  data relation 

![Pasted image 20240325081530](media/Pasted%20image%2020240325081530.png)



Vậy làm sao để xác định số data relation? 
Ví dụ kéo MasoDDH vào trong form => tạo binding source và table adapter tương ứng 
=> Ta giữ lại bds và table adt còn cái label và input thì mình xóa đi 
![Pasted image 20240325082151](media/Pasted%20image%2020240325082151.png)


Cái binding source được tạo ra là FK của nhan vien 
(đổi tên binding source thành bds nha)
![Pasted image 20240325082347](media/Pasted%20image%2020240325082347.png)

Tương tự với 2 data table còn lại  nếu có foreign key


Oke vậy h đến phần sửa code 

Form load 
Ta chỉnh thứ tự để load nhân viên rồi mới load các bảng liên quan (tải về đầu 1 trước)
![Pasted image 20240325082639](media/Pasted%20image%2020240325082639.png)

![Pasted image 20240325082736](media/Pasted%20image%2020240325082736.png)



Biến toàn cục lưu vị trí được thêm và xóa  để phục vụ undo
![Pasted image 20240326234744](media/Pasted%20image%2020240326234744.png)

![Pasted image 20240326234945](media/Pasted%20image%2020240326234945.png)


Phân quyền ảnh hưởng đến khả năng thay đổi chi nhánh và quyền thêm xóa dữ liệu 
![Pasted image 20240326234821](media/Pasted%20image%2020240326234821.png)


![Pasted image 20240326234923](media/Pasted%20image%2020240326234923.png)



Grid control là đối tượng dữ liệu còn Grid view là giao diện 



Phục hồi => cancel edit  => Không tối ưu ta cần dùng stack để undo nhiều hơn 
![Pasted image 20240326235230](media/Pasted%20image%2020240326235230.png)

Thêm => bỏ thêm  => nút lệnh thêm đã được thực hiện => button thêm đang được enable = false => đưa dbsNV.position = vitri

Sửa => Hủy sửa 


# Chuyển nhân viên 
Không thể thay đổi khóa  ngoại nên ta phải tạo record mới và đánh dấu record cũ với tư cách không hoạt động được nữa 
Sử dụng **soft delete** 
![Pasted image 20240418194926](media/Pasted%20image%2020240418194926.png)