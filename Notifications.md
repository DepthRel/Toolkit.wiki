###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit).[Components](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit.Components)


[Notifications](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit.Components/Notifications) is a comprehensive user interaction solution from `ViewModel`. It is a set of classes that will initiate a call to UI functions at a higher level of the View, without directly interacting with the View shell.

The main interfaces of the namespace:
* [IMessage](https://github.com/DepthRel/Toolkit/blob/master/src/Toolkit.Components/UI/IMessage.cs) - it has the `Write` method. This method involves simply informing the user with any kind of information.
```csharp
// invoking a class method that implements an interface
IMessageClassObject.Write();
```


* [IRequest](https://github.com/DepthRel/Toolkit/blob/master/src/Toolkit.Components/UI/IRequest.cs) - It has the `Request` method, which returns an object of the universal type that serves as the result of the request. This method assumes the user to select a further scenario.
```csharp
// Invoking a class method that implements an interface
IRequest<string> message = new // some class implemented IRequest<T>
string result = Request();
```