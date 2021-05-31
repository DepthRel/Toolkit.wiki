###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit).[UI.WPF](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit.UI.WPF).[Controls](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit.UI.WPF/Controls).[PlaceholderTextBox](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit.UI.WPF/Controls/PlaceholderTextBox.xaml.cs).[[XAML](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit.UI.WPF/Controls/PlaceholderTextBox.xaml)]


The [PlaceholderTextBox](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit.UI.WPF/Controls/PlaceholderTextBox.xaml.cs) control is an advanced TextBox control.

The main advanced features are the following properties:
* [Placeholder](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit.UI.WPF/Controls/PlaceholderTextBox.xaml.cs#L129)
```xaml
<controls:PlaceholderTextBox PlaceholderText="Type here!" />
```
* [Clear text button](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit.UI.WPF/Controls/PlaceholderTextBox.xaml.cs#L161)
```xaml
<controls:PlaceholderTextBox
    ClearButtonEnable="True"
    ClearButtonForeground="Red"
    ClearButtonVisibility="Visible" />
```
* As well as general properties of `TextBox`, such as: `SpellCheck`, `CaretBrush`, `[]ContentAlignment`, `Font` settings etc.