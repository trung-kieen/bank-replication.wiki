
Add row to datatable 
```csharp
    private void BtnPaste_Click(object sender, EventArgs e)
    {
        DataRow drToAdd = CopyDatagridValues(dataGridView1.CurrentRow);
        DataTable dataTable = (DataTable)dataGridView1.DataSource;

        dataTable.Rows.Add(drToAdd.ItemArray);
        dataTable.AcceptChanges();
    }
```


