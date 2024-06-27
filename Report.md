Các form thường thực hiện các thao tác tạo dữ liệu => thường sử dụng các kỹ thuật như giao tác phân tán, xử lý song song để cập nhập dữ liệu như số dư tài khoản 
Với report thường thực hiện đọc dữ liêu nên không có thay đổi dữ liệu không có việc sử dụng giao tác, nhưng để tiết kiệm chi phí lọc dữ liệu ta thường dùng các kỹ thuật như view, bảng ảo, cusor hay giao tác phân tán kéo dữ liệu từ nhiều site về.

Tùy chỉnh chọn dotnet framework của dự án hướng tới 

![Pasted image 20240406211721](media/Pasted%20image%2020240406211721.png)
Chọn 4.6 hay nào cũng được miễn là tương thích 
![Pasted image 20240406211738](media/Pasted%20image%2020240406211738.png)


Thiết kế layout và những dataset được phân bố như nào 
Hình dung SP và view cần phải sài để có được dữ liệu mong muốn 

Ví dụ 
![Pasted image 20240406221052](media/Pasted%20image%2020240406221052.png)
Xem xét mô hình dữ liệu tổng thể để biết dữ liệu cần lấy 
![Pasted image 20240406221134](media/Pasted%20image%2020240406221134.png)
Nếu loại = 'N' => Dùng bảng phiếu nhập và chi tiết phiếu nhật  và vật tư
Nếu loại = 'X' => Dùng bảng phiếu xuất và chi tiết phiếu xuất và vật tư
Cuối cùng cột tỉ giá có thể tính toán từ cột số lượng và đơn giá từ cột mới tính toán trong report

Ở đầu report có tiêu đề chứ tên report và nhân viên lập phiếu 
![Pasted image 20240406221505](media/Pasted%20image%2020240406221505.png)

Ngoài ra mới trang mới luôn cần có tên cột để người đọc nắm được ngữ cảnh ta gọi thành phần này là page header 
Và số trang gọi là page footer 
![Pasted image 20240406221605](media/Pasted%20image%2020240406221605.png)


Sum của cột nằm ở dòng cuối cùng của report filter, không nên đặc ở query footer 
![Pasted image 20240406221730](media/Pasted%20image%2020240406221730.png)


Loại report này là Standard report có tham số là @manv, @loai, @nam nên cần có dữ liệu từ form gửi tới để tạo report tương ứng với nhân viên, loại và năm 
![Pasted image 20240406222041](media/Pasted%20image%2020240406222041.png)

Các tham số sẽ ảnh hưởng tới dữ liệu tương ứng trong report: loại, năm, tên nhân viên lập báo cáo
![Pasted image 20240406222130](media/Pasted%20image%2020240406222130.png)






# Thiết kế report 

Thay đổi nguồn cung cấp dữ liệu 
Xíu nữa ta sẽ gửi chuỗi kết nối cho DataSource này 

![Pasted image 20240407003427](media/Pasted%20image%2020240407003427.png)

Các cột có hình biểu tượng database là control đã được binding 
![Pasted image 20240407003545](media/Pasted%20image%2020240407003545.png)

Các label / `XRlabel` sẽ được sử dụng nên được đổi tên cho dễ nhớ như `lblHoTen`
![Pasted image 20240407003645](media/Pasted%20image%2020240407003645.png)


Cell nên được border để dễ nhìn, đối tượng label thì không border được 
![Pasted image 20240407003853](media/Pasted%20image%2020240407003853.png)

Ta có thể sử dụng XRTable để tạo lại từ đầu 

Ta phải thêm cột trị giá tính được bằng các field khác 
![Pasted image 20240407071344](media/Pasted%20image%2020240407071344.png)
![Pasted image 20240407004239](media/Pasted%20image%2020240407004239.png)

Right click 
![Pasted image 20240407071614](media/Pasted%20image%2020240407071614.png)

![Pasted image 20240407071832](media/Pasted%20image%2020240407071832.png)

`cal` prefix name for `caculative` field 
![Pasted image 20240407071851](media/Pasted%20image%2020240407071851.png)

Thêm cột vào công thức bằng việc đúp chuột 
![Pasted image 20240407072034](media/Pasted%20image%2020240407072034.png)

Nới rộng để thêm cột mới vào bảng 
![Pasted image 20240407072141](media/Pasted%20image%2020240407072141.png)

Phải chuột để thêm 
![Pasted image 20240407072213](media/Pasted%20image%2020240407072213.png)
Lặp lại để vừa tạo new cell vừa tạo new header 
![Pasted image 20240407072834](media/Pasted%20image%2020240407072834.png)
Ở giá trị cell thì ta cần binding với cột calTriGia
![Pasted image 20240407073026](media/Pasted%20image%2020240407073026.png)


Quy ước đặt tên các phần chữ trong form là label (trong report thì nó là đối tượng `XRLabel`) `lbl` tiết đầu ngữ 
Ví dụ như đây là lblTieuDe
![Pasted image 20240407073220](media/Pasted%20image%2020240407073220.png)


Hay đặt tên là `lblHoTen`
![Pasted image 20240407074405](media/Pasted%20image%2020240407074405.png)

Nói chung class của form sẽ giao tiếp và thay đổi giá trị thuộc tính trong class report nên ta cần chỉnh các thuộc tính này là public 
![Pasted image 20240407074507](media/Pasted%20image%2020240407074507.png)

Ta phải chuột để thêm tổng cột trị giá vào khu vực ReportFooter 
![Pasted image 20240407074605](media/Pasted%20image%2020240407074605.png)

Ta thêm field tổng trị giá bằng cách đưa binding cột trị giá vào rồi đổi công thức. Cụ thể như sau
![Pasted image 20240407074751](media/Pasted%20image%2020240407074751.png)



Vào summary để tùy chỉnh 


![Pasted image 20240407074858](media/Pasted%20image%2020240407074858.png)

Chọn công thức tính và format cho string 
![Pasted image 20240407074958](media/Pasted%20image%2020240407074958.png)
Để nhóm các cột ví dụ như cùng một ngày t dùng merge cell cho cột đó 
![Pasted image 20240424090908](media/Pasted%20image%2020240424090908.png)
Constructor cho khởi tạo rp
![Pasted image 20240407075537](media/Pasted%20image%2020240407075537.png)

Ban đầu không có constructor này nên ta vào trong code của report để tự tạo 
![Pasted image 20240407080418](media/Pasted%20image%2020240407080418.png)



Require `using DevExpress.XtraReports.UI;`
![Pasted image 20240424075711](media/Pasted%20image%2020240424075711.png)

![Pasted image 20240424081746](media/Pasted%20image%2020240424081746.png)


Hướng dẫn binding với DTO [[HRM](youtube.com))

Có thể lưu dữ liệu trong gridview về một DTO object rồi từ object map qua report 

![Pasted image 20240424082102](media/Pasted%20image%2020240424082102.png)

![Pasted image 20240424082334](media/Pasted%20image%2020240424082334.png)
![Pasted image 20240424082141](media/Pasted%20image%2020240424082141.png)

![Pasted image 20240424082205](media/Pasted%20image%2020240424082205.png)
Truyền object hợp đồng bằng các tìm kiếm trong list hợp đồng rồi truyền object này vào cho report 
![Pasted image 20240424082529](media/Pasted%20image%2020240424082529.png)
Khi đó report có thể sử dụng các property của object dto hd
![Pasted image 20240424082738](media/Pasted%20image%2020240424082738.png)
![Pasted image 20240424082014](media/Pasted%20image%2020240424082014.png)


How to save to file ?? 
[Create a Report in Code | .NET Reporting Tools | DevExpress Documentation](https://docs.devexpress.com/XtraReports/115726/detailed-guide-to-devexpress-reporting/reporting-api/create-reports-in-code)

Mapping object by hand 
[Create a Table Report in Code | .NET Reporting Tools | DevExpress Documentation](https://docs.devexpress.com/XtraReports/403672/detailed-guide-to-devexpress-reporting/reporting-api/create-reports-in-code/create-a-simple-report-with-a-data-bound-table)

![Pasted image 20240424090633](media/Pasted%20image%2020240424090633.png)
![Pasted image 20240424090559](media/Pasted%20image%2020240424090559.png)


![Pasted image 20240425180740](media/Pasted%20image%2020240425180740.png)
# Group field 
Với thông kê theo chi nhánh thì việc dùng merge cell cho chi nhánh hiển thị không tốt vì số lượng record cùng chi nhánh vượt quá một trang => nên nhóm chúng lại 
[](https://devexpress.github.io/dotnet-eud/reporting-for-web/articles/report-designer/shape-report-data/group-and-sort-data/group-data-by-a-custom-field.html#:~:text=Insert%20the%20Group%20Header%20band%2C%20select%20the%20Group,the%20button%20to%20disable%20sorting%20in%20grouped%20data.)
[](https://www.youtube.com/watch?v=sAtzkel1Bi8&ab_channel=FoxLearn|DevExpress%20Tutorial%20-%20Grouping%20Data%20in%20Tables%20Report%20C#%20.NET%20|%20FoxLearn%20(youtube.com)]]

