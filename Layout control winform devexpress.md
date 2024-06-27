![[Pasted image 20240515071953.png]]
Use groupcontrol for panel control with header title

Overview some layout manager 
[Form Layout Managers and Containers | WinForms Controls | DevExpress Documentation](https://docs.devexpress.com/WindowsForms/114577/controls-and-libraries/form-layout-managers)
Fast form design 
[Layout Control | WinForms Controls | DevExpress Documentation](https://docs.devexpress.com/WindowsForms/3407/controls-and-libraries/form-layout-managers/layout-and-data-layout-controls/layout-control/layout-control)
[[youtube.com)](https://www.youtube.com/watch?v=odYs4zfiZwM&ab_channel=DevExpress|DevExpress WinForms Editors: Layout Control (youtube.com)]]


Table layout panel for panel with percent size => responsive
[[https://www.youtube.com/watch?v=pybW6YxZHRQ&ab_channel=DoriDori|C# 강의 Winform 2]] 33 동적 Layout 만들기 (TableLayoutPanel, SplitContainer) (youtube.com)]]
![[Pasted image 20240515075948.png]]
Set main container to Top, Left, Bottom, Right to response to center 
![[Pasted image 20240515110433.png]]


# Popup bar menu 
Use barmanger and run designer
![[Pasted image 20240523074704.png]]

We create a popup menu for display when right click on grid view 

![[Pasted image 20240523074847.png]]

```c#
        private void gcTaiKhoan_MouseUp(object sender, MouseEventArgs e)
        {
            if(e.Button == MouseButtons.Right)
            {
                popupMenu1.ShowPopup(Control.MousePosition);

            }
        }

```

[[https://www.youtube.com/watch?v=tdmwnKm8qVI&ab_channel=CAMSDeveloper|Part 7 how to create popup menu in c# DevExpress (youtube.com]]]]
