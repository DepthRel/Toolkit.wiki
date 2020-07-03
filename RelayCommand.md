###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit).[ViewModels](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit/ViewModels)


The [RelayCommand](https://github.com/DepthRel/Toolkit/blob/master/src/Toolkit/ViewModels/RelayCommand.cs) class implements the ICommand interface and allows to set the behavior of the Execute method using a delegate. In addition, a generalized version of the class is implemented.

The main features of the class:
* [Execute](https://github.com/DepthRel/Toolkit/blob/d5a71c7d16a3728bb23149a9d81052defcd1f37a/src/Toolkit/ViewModels/RelayCommand.cs#L38)
```csharp
IList<string> list = new List<string>();

ICommand command = new RelayCommand(arg =>
{
    list.Add((string)arg);
});

command.Execute("string");
```
* [Generic execute](https://github.com/DepthRel/Toolkit/blob/d5a71c7d16a3728bb23149a9d81052defcd1f37a/src/Toolkit/ViewModels/RelayCommand.cs#L77)
```csharp
IList<string> list = new List<string>();

ICommand command = new RelayCommand<string>(arg =>
{
    list.Add(arg);
});

command.Execute("string");
```