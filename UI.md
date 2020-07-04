###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit).[Components](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit.Components)


[UI](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit.Components/UI) is a comprehensive user interaction solution from `ViewModel`. It is a set of classes that will initiate a call to UI functions at a higher level of the View, without directly interacting with the View shell.

The main interfaces of the namespace:
* [IMessage](https://github.com/DepthRel/Toolkit/blob/master/src/Toolkit.Components/UI/IMessage.cs) - it has the `Write` method, which takes the text of the message and its title as arguments. This method involves simply informing the user with any kind of information.
```csharp
// invoking a class method that implements an interface
Write("Message text, "Message title");
```


* [IResolutionMessage](https://github.com/DepthRel/Toolkit/blob/master/src/Toolkit.Components/UI/IResolutionMessage.cs) - It has the `Write` method, which takes the text of the message and its title as arguments, and returns an object of the universal type that serves as the result of the request. This method assumes the user to select a further scenario.
```csharp
// Invoking a class method that implements an interface
IResolutionMessage<string> message = new // some class implemented IResolutionMessage<T>
string result = Write("Message text, "Message title");
```