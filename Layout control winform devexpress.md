![Pasted image 20240515071953](media/Pasted%20image%2020240515071953.png)
Use groupcontrol for panel control with header title

Overview some layout manager 
[Form Layout Managers and Containers | WinForms Controls | DevExpress Documentation](https://docs.devexpress.com/WindowsForms/114577/controls-and-libraries/form-layout-managers)
Fast form design 
[Layout Control | WinForms Controls | DevExpress Documentation](https://docs.devexpress.com/WindowsForms/3407/controls-and-libraries/form-layout-managers/layout-and-data-layout-controls/layout-control/layout-control)
[DevExpress WinForms Editors: Layout Control (youtube.com)](youtube.com))


Table layout panel for panel with percent size => responsive
[](https://www.youtube.com/watch?v=pybW6YxZHRQ&ab_channel=DoriDori|C#%20강의%20Winform%202) 33 동적 Layout 만들기 (TableLayoutPanel, SplitContainer) (youtube.com)]]
![Pasted image 20240515075948](media/Pasted%20image%2020240515075948.png)
Set main container to Top, Left, Bottom, Right to response to center 
![Pasted image 20240515110433](media/Pasted%20image%2020240515110433.png)


# Popup bar menu 
Use barmanger and run designer
![Pasted image 20240523074704](media/Pasted%20image%2020240523074704.png)

We create a popup menu for display when right click on grid view 

![Pasted image 20240523074847](media/Pasted%20image%2020240523074847.png)

```c#
        private void gcTaiKhoan_MouseUp(object sender, MouseEventArgs e)
        {
            if(e.Button == MouseButtons.Right)
            {
                popupMenu1.ShowPopup(Control.MousePosition);

            }
        }

```

[Create popup menu](https://www.youtube.com/watch?v=tdmwnKm8qVI&ab_channel=CAMSDeveloper|Part%207%20how%20to%20create%20popup%20menu%20in%20c#%20DevExpress%20(youtube.com)]]
