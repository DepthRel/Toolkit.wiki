###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit).[UI.WPF](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit.UI.WPF).[Controls](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit.UI.WPF/Controls).[FontIcon](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit.UI.WPF/Controls/FontIcon.xaml.cs).[[XAML](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit.UI.WPF/Controls/FontIcon.xaml)]


The [FontIcon](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit.UI.WPF/Controls/FontIcon.xaml.cs) control for showing icons in the application. The list of available icons is presented on the website: [Segoe MDL2 icons](https://docs.microsoft.com/en-us/windows/uwp/design/style/segoe-ui-symbol-font).

The main advanced features are the following properties:
* [Icon](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit.UI.WPF/Controls/FontIcon.xaml.cs#L22)
```xaml
<controls:FontIcon Icon="Save" />
```
* Other properties
```xaml
<controls:FontIcon FontSize="28" Icon="Save" Foreground="Red" >
    <controls:FontIcon.Effect>
        <DropShadowEffect BlurRadius="10" Color="Blue" Direction="-90"/>
    </controls:FontIcon.Effect>
</controls:FontIcon>
```