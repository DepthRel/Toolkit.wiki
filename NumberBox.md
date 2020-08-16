###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit).[UI.WPF](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit.UI.WPF).[NumberBox](https://github.com/DepthRel/Toolkit/blob/master/src/Toolkit.UI.WPF/NumberBox.xaml.cs).[[XAML](https://github.com/DepthRel/Toolkit/blob/master/src/Toolkit.UI.WPF/NumberBox.xaml)]


The [NumberBox](https://github.com/DepthRel/Toolkit/blob/master/src/Toolkit.UI.WPF/PlaceholderTextBox.xaml.cs) control is an advanced TextBox control for working with numbers.

The main advanced features are the following properties:
* [Value](https://github.com/DepthRel/Toolkit/blob/20709f5a6cd60f5ef30c86d65b1d185aba6dd4c0/src/Toolkit.UI.WPF/NumberBox.xaml.cs#L134)
```xaml
<controls:NumberBox Value="10" />
```
* [MaxValue](https://github.com/DepthRel/Toolkit/blob/20709f5a6cd60f5ef30c86d65b1d185aba6dd4c0/src/Toolkit.UI.WPF/NumberBox.xaml.cs#L153) and [MinValue](https://github.com/DepthRel/Toolkit/blob/20709f5a6cd60f5ef30c86d65b1d185aba6dd4c0/src/Toolkit.UI.WPF/NumberBox.xaml.cs#L159) with logical control 
```xaml
<controls:NumberBox MinValue="10" MaxValue=150" />
```
* [Step](https://github.com/DepthRel/Toolkit/blob/20709f5a6cd60f5ef30c86d65b1d185aba6dd4c0/src/Toolkit.UI.WPF/NumberBox.xaml.cs#L165), [StepUp](https://github.com/DepthRel/Toolkit/blob/20709f5a6cd60f5ef30c86d65b1d185aba6dd4c0/src/Toolkit.UI.WPF/NumberBox.xaml.cs#L171) and [StepDown](https://github.com/DepthRel/Toolkit/blob/20709f5a6cd60f5ef30c86d65b1d185aba6dd4c0/src/Toolkit.UI.WPF/NumberBox.xaml.cs#L177)
```xaml
<controls:NumberBox Step="2" StepDown="1" StepUp="3" />
```
* [Placeholder](https://github.com/DepthRel/Toolkit/blob/20709f5a6cd60f5ef30c86d65b1d185aba6dd4c0/src/Toolkit.UI.WPF/NumberBox.xaml.cs#L205)
```xaml
<controls:NumberBox PlaceholderText="Type here!" />
```
* [Clear text button](https://github.com/DepthRel/Toolkit/blob/20709f5a6cd60f5ef30c86d65b1d185aba6dd4c0/src/Toolkit.UI.WPF/NumberBox.xaml.cs#L266)
```xaml
<controls:NumberBox
    ClearButtonEnable="True"
    ClearButtonForeground="Red"
    ClearButtonVisibility="Visible" />
```
* As well as general properties of `TextBox`, such as: `CaretBrush`, `[]ContentAlignment`, `Font` settings etc.