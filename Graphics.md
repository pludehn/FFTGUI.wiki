WPF: 
1. Initialize MainWindow. Have .xaml and .xaml.cs.

Add Canvas to draw on (There are multiple types, Canvas is simplest):
1. Add in MainWindow.xaml
<Canvas Name="Main" Background="White" Loaded="Draw_Graphics" MouseDown="Canvas_MouseDown_1" MouseMove="Canvas_MouseMove_1">
		<Canvas HorizontalAlignment="Left" Height="393" Margin="10,10,0,0" VerticalAlignment="Top" Width="762"/></Canvas>
2. By default, most of the Canvas attributes will be filled in. Add MouseDown = "Canvas_MouseDown_1" and MouseMove="Canvas_MouseMove_1". These are the only ones that need to be added, and make sure background color is set.



Adding Event handler function(This case MouseEvent):
1. Add "MouseButtonEventHandler paintSurface"
2. private void Canvas_MouseDown_1(object sender, System.Windows.Input.MouseButtonEventArgs e)
{ 
//code
}

