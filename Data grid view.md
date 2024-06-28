# Common concept 
[Docs](https://docs.devexpress.com/WindowsForms/2385/common-features/data-binding/traditional-data-binding-methods)

![Pasted image 20240327002601](media/Pasted%20image%2020240327002601.png)
Data-aware controls usually provide the **DataSource** and **DataMember** properties that let you bind them to a data source. In most cases, a control can be bound to a data source using the **DataSource** property alone (the **DataMember** property is left set to an empty string).

A data source (e.g., a DataSet object) may contain several lists, tables or data relationships. To bind the control in this case, set the control’s **DataSource** property to the aggregated data source and set its **DataMember** property to the name that identifies the desired table/list/data relationship
```csharp
DataGridView1.AutoGenerateColumns = true;
DataGridView1.DataSource = ds; // dataset
DataGridView1.DataMember = "TableName"; // table name
```

```csharp
gridview1.DataSource = ds.Tables[0]; <-- Use index or your table name which you want to bind
gridview1.DataBind();
```

Data set chứa một nhóm các table nên ta có thể phải cụ thể hóa bảng được sử dụng trong dataset C#
```
var rows = nhanVienDS1.Tables[0].Rows;
```
Ngoài ra  ta có thể sử dụng tên table luôn 
```c#
da.Update(ds.Table["Khoa"]);
```



Grid view hay grid control là đối tượng thể hiện hiển thị của dữ liệu từ Binding Source vậy nên khi thiết kế các chứa năng CURD ta sẽ chủ yếu làm việc với Binding Source
___
[Binding and control data](https://docs.devexpress.com/WindowsForms/2163/common-features/data-binding/how-to-bind-gridcontrol-to-database-and-implement-master-detail-mode-at-design-time)
**Posting Data Back to the Database**
You can run the project and begin editing data. The changes will be saved in the underlying DataTable objects, but they will not be saved in the database. To complete the example, write the code that posts the changes in the OrdersDataTable and Order_DetailsDataTable tables back to the database. The **FormClosing** event is handled for this purpose.



```c#
private void Form1_FormClosing(object sender, FormClosingEventArgs e) { DevExpress.XtraGrid.Views.Base.BaseView view = gridControl1.FocusedView; if (!(view.PostEditor() && view.UpdateCurrentRow())) { e.Cancel = true; return; } ordersTableAdapter.Update(nwindDataSet.Orders); order_DetailsTableAdapter.Update(nwindDataSet.Order_Details); }
```

___ 
After an end-user has modified one row and tries to navigate to another, the [ColumnView.RowUpdated](https://docs.devexpress.com/WindowsForms/DevExpress.XtraGrid.Views.Base.ColumnView.RowUpdated) event fires. Handle this event to call required data source API.
If a row is removed, handle [ColumnView.RowDeleted](https://docs.devexpress.com/WindowsForms/DevExpress.XtraGrid.Views.Base.ColumnView.RowDeleted).

```C#
this.gridView1.Columns["Date"].UnboundDataType = typeof(DateTime);
```
____


[Binding data with data from a form](https://www.youtube.com/watch?v=GyLlpBZGsrE&ab_channel=ProgrammersNerds)
				


[Insert, update and delete data in datagridview without using database](https://www.youtube.com/watch?v=Uoz4NS15lj8&ab_channel=ProgrammingforEverybody|Programming%20C#:%20insert,%20update%20and%20delete%20data%20in%20datagridview%20without%20using%20database%20(youtube.com)]]

[How to Add, Save, Print and Delete Data from DataGridView in C#](https://www.youtube.com/watch?v=Ma_sgNYkMDs&ab_channel=DJOamen|How%20to%20Add,%20Save,%20Print%20and%20Delete%20Data%20from%20DataGridView%20in%20C#%20(youtube.com)]]


Thêm và xóa dữ liệu trong dataset 

[[Devexpress 19.1 Tutorial] Hướng Dẫn Sử Dụng Control GridControl| Lập Trình Visual Studio 2019 - YouTube](https://www.youtube.com/watch?v=4H0lDEwuKuY&ab_channel=NguyenXuanNghia)



![Pasted image 20240327001652](media/Pasted%20image%2020240327001652.png)


![Pasted image 20240327001730](media/Pasted%20image%2020240327001730.png)

Grid control để kết nối với dữ liệu

Grid view để kết nối với giao diện



# Một số code ví dụ 




```C#
manv = ((DataRowView)nhanVienBds[nhanVienBds.Position])["MANV"].ToString();
nhanVienBds.RemoveCurrent();

```
Binding source chứa danh sách các record nên ta có thể truy xuất giống như mảng các đối tượng `DataRowView`

Các đối tượng `DataRowView` chứa các thuộc tính giống như cấu trúc dữ liệu `HashMap` để ta truy xuất các key để lấy value với key là tên các `column`
```C# 
macn = ((DataRowView)nhanVienBds[0])["MACN"].ToString();
```

Gán chuỗi kết nối bằng biến kết nối toàn cục. Việc update sẽ khiến `TableAdapter` tìm kiếm các thay đổi trong `bindingsource` lưu lại thay đổi này lên hệ thống sql
```C#
nhanVienTableAdapter1.Connection.ConnectionString = Program.connstr;
nhanVienTableAdapter1.Update(nhanVienDS1.NhanVien);
```
Update single row not entire data set 
```C#
DataRowView drv = (DataRowView)source.AddNew();
        grupoTableAdapter.Update(drv.Row);
        grupoBindingSource.Position = grupoBindingSource.Find("ID", drv.Row.ItemArray[0]);
```


Ta có thể gán vị trí được chọn 
```C#
nhanVienBds.Position = nhanVienBds.Find("MANV", manv);
```
Load dữ liệu từ SQL về đổ lại khuôn cho dữ liệu trong bảng để hiển thị với `TableAdapter` là đối tượng cầu nối chuyển đổi dữ liệu.
```C#
nhanVienTableAdapter1.Fill(nhanVienDS1.NhanVien);
	```

Kiểu dữ liệu của các đối tượng hàng ngang là `DataRowView`

```C#
DataRowView drv = (DataRowView)myBindingSource.Current;
```

```C#
DataRowView drv = (DataRowView)myBindingSource.AddNew();
```

Row from event handle 
![Pasted image 20240331185246](media/Pasted%20image%2020240331185246.png)


# Self fill data set  with query

![Pasted image 20240331200724](media/Pasted%20image%2020240331200724.png)

![Pasted image 20240331200749](media/Pasted%20image%2020240331200749.png)
# Advance 
[[Devexpress](youtube.com))
# CURD method 
`gv.AddNewRow()`
`gv.OptionsNavigation.AutoFocusNewRow = true`
`gv.DeleteSelectedRows()`

```C#
if(ds.HasChange()){
	da.Update(ds.Table["Khoa"]);
}
```

[kết nối SQL với form trong c# , datagirdview , thêm, xóa sửa dử liệu trong datagirdview (youtube.com)](https://www.youtube.com/watch?v=N4WgLERqul8&ab_channel=TechDevTV)
[c# - Simple way to copy or clone a DataRow? - Stack Overflow](https://stackoverflow.com/questions/12025012/simple-way-to-copy-or-clone-a-datarow)