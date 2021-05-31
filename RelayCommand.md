###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit).[Components](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit.Components).[ViewModels](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit.Components/ViewModels)


The [RelayCommand](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit.Components/ViewModels/RelayCommand.cs) class implements the ICommand interface and allows to set the behavior of the Execute method using a delegate. In addition, a generalized version of the class is implemented.

The main features of the class:
* [Execute](https://github.com/DepthRel/Toolkit/blob/fd130e8634709f7616b9ab3c5b8ec7966b75060e/src/Toolkit.Components/ViewModels/RelayCommand.cs#L38)
```csharp
IList<string> list = new List<string>();

ICommand command = new RelayCommand(arg =>
{
    list.Add((string)arg);
});

command.Execute("string");
```
* [Generic execute](https://github.com/DepthRel/Toolkit/blob/fd130e8634709f7616b9ab3c5b8ec7966b75060e/src/Toolkit.Components/ViewModels/RelayCommand.cs#L77)
```csharp
IList<string> list = new List<string>();

ICommand command = new RelayCommand<string>(arg =>
{
    list.Add(arg);
});

command.Execute("string");
```