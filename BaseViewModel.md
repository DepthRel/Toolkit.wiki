###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit).[ViewModels](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit/ViewModels)


[BaseViewModel](https://github.com/DepthRel/Toolkit/blob/master/src/Toolkit/ViewModels/BaseViewModel.cs) - an abstract class that implements the INotifyPropertyChanged interface. It is primarily intended for inheritance by classes representing the ViewModel wrapper in WPF and UWP.

The main features of the class:
* OnPropertyChanged
```csharp
private string someProperty;

public string SomeProperty
{
    get => someProperty;
    set
    {
        someProperty = value;
        OnPropertyChanged(); // no need to specify a method name like OnPropertyChanged(nameof(SomeProperty));
    }
}
```


* SetProperty
```csharp
private string someProperty;

public string SomeProperty
{
    get => someProperty;
    set => SetProperty(ref someProperty, value); // the call to OnPropertyChanged () is encapsulated inside the method
}
```