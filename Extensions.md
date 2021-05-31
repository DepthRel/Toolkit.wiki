###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit).[Sequences](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit/Sequences)


[Extensions](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit/Sequences/Extensions.cs) - a class for storing methods for working with sequences, as well as similar extension methods.

The main features of the class:
* [Reorder](https://github.com/DepthRel/Toolkit/blob/d5a71c7d16a3728bb23149a9d81052defcd1f37a/src/Toolkit/Sequences/Extensions.cs#L29)
```csharp
var list = new List<int>() { 1, 2, 3, 4, 5 };

var reorderedList = Extensions.Reorder(list).ToList(); // usual method
var reorderedList = list.Reorder().ToList(); // extension methods
```


* [Swap](https://github.com/DepthRel/Toolkit/blob/d5a71c7d16a3728bb23149a9d81052defcd1f37a/src/Toolkit/Sequences/Extensions.cs#L40)
```csharp
int first = 1;
int second = 20;

Extensions.Swap(ref first, ref second); // now first is 20 and second is 1
```


* And others