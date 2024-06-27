# Chương 3 
Ưu tiên tìm gần trước  rồi mới xử lý server ở xa sau => Ứng dụng để tìm kiếm dữ liệu từ các server phân tán. 
Gom dữ liệu đã xử lý tính toán về từ các phân mảnh là một ứng dụng khác của phân tán
___
Nguyên tắc thiết kế các phân mảnh như nào là hợp lý? 
Đáp ứng các tiêu chuẩn như: tính đầy đủ và tính cực tiểu 
- Cực tiểu: ứng với một site phải có một mục đính sử dụng cụ thể, nếu lý tưởng thì tần suất hoạt động của chúng như nhau. Nhìn chung phải có một ứng dụng truy xuất tới phân mảnh đấy 
- Đẩy đủ: xác suất truy cập tới phân mảnh của ứng dụng là như nhau 


___
# Mục tiêu của phân tán 
## Truy xuất cục bộ: 
- chia nhỏ dữ liệu => tăng tốc độ truy xuất, tăng tính bảo mật dữ liệu. Để truy xuất cục bộ được hiệu quả => dữ liệu cục bộ nên chứa nhiều dữ liệu 

Thứ tự xử lý dữ liệu phân tán? 
Xử lý trên site cục bộ trước rồi mới tới site khác 
=> Nếu cục bộ sẵn sàng dữ liệu tốt thì không cần phải kết nối với site khác => Nếu dữ liệu không cần tính bảo mật cao thì việc để cho nó nhân bản tăng tốc độ truy xuất cục bộ là việc nên xem xét 
## Tính sẵn sàng 
Càng nhiều site thì thì khi ở site này không hoạt động thì vẫn có site khác để lấy dữ liệu 
=> Phân hoạch làm giảm tính sẵn sàng, nhân bản tăng tính sẵn sàng 
## Phân bố tải 
Dữ liệu lưu trữ nhỏ hơn dữ liệu gốc => giảm áp lực 
Nên phân bố tải như nào là hợp lý? đồng đều và lượng dữ liệu và xử lý 
Một ứng dụng đặc biệt của phân bố tải là xử lý song song khi kết hợp bộ xử lý của nhiều site khác nhau làm việc để trả về dữ liệu 
## Chi phí lưu trữ 
Tổng thể sẽ tốn hơn với việc không có.

# Hướng tiếp cận phân tán dữ liệu 
Trên xuống 
Dưới lên
Ví dụ công ty có 3 chi nhánh có dữ liệu được lưu trữ qua các năm và dữ liệu của mỗi chi nhánh lưu theo cấu trúc thiết kế cơ sở dữ liệu khác nhau => Sự thiếu nhất quán dữ liệu. Như lưu giới tính có chi nhánh lưu là kiểu INT có chi nhánh lưu là NVARCHAR. Hay là việc phiếu nhập phiếu xuất lưu chung bảng hay riêng, dữ liệu có dấu hay không có dấu  => Rối 
Giải pháp: 
- Thiết kế mô hình dữ liệu tổng quát chung 
- Chuyển dữ liệu từ các chi nhánh vào mô hình tổng quát 
- Tạo các phân mảnh con và phân tán dữ liệu 
# Thiết kế phân mảnh ngang như thế nào để đầy đủ và cực tiểu 
Khi bài toán phân tán dữ trên nhiều hơn 1 vị từ: như phòng ban => chia phân mảnh theo phòng ban 

Chẳng hạn ta có dữ liệu theo 2 vị từ mã phòng ban và nghiệp vụ 
![Pasted image 20240406042633](media/Pasted%20image%2020240406042633.png)




# Ưu và nhược khi truy xuất xử lý về site chủ 
Giảm tính bảo mật dữ liệu  nếu truy xuất về site chủ 
Nếu không truy xuất về site chủ thì? Ưu là bảo mật dữ liệu. Nhược nếu lấy dữ liệu từ site khác (chi nhánh khác) mà chi nhánh đấy hiện không hoạt động => bất tiện 

# Phân mảnh ngang dẫn xuất 
Phân mảnh theo điều kiện của phân mảnh ngang để phục vụ việc tái thiết 
# Nên chọn các cột dữ liệu cho phân mảnh dọc như thế nào 

Nên chọn các cột dữ liệu từ bảng sao cho có cột là khóa chính để đảm bảo tái thiết. Tuy nhiên việc lấy cột từ bảng khác giúp giảm chi phí lấy dữ liệu từ bảng nếu ta lấy nhân bản cột đấy 
Nên chọn các cột dữ liệu mà cần sử dụng thôi.

VD: 2 phân mảnh dọc 
nhân viên đưa về phòng kế toán gồm: mã nhân viên, lương, thuế 
nhân viên đưa về phòng tổ chức gồm: mã nhân viên, mã phòng ban, họ tên, mã người quản lý
Vậy nếu phòng kế toán cần in bảng lương => cần họ tên => tốn chi phí lấy thêm dữ liệu => chấp nhận nhân bản để sử dụng luôn.
# Các thuộc tính phân mảnh dọc `NOT NULL` thì nên phân tán như thế nào? 
bắt buộc phải đưa qua phân mảnh dọc 
# Ánh xạ 1 publication sang 1 subscriber hay nhiều thì hợp lý? 

Nếu máy chết thì không có backup thì không ổn tuy nhiên lại bảo mật dữ liệu.
Nếu chứa dữ liệu ở 2 site => tốn thêm chi phí lưu trữ.