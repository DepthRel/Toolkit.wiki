###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/Sources/Toolkit)


[Condition](https://github.com/DepthRel/Toolkit/blob/master/Sources/Toolkit/Condition.cs) - allows you to build a chain of logical conditions. It can be useful in a large number of conditions, for example, when querying data using EntityFramework. The object of the Condition class is implicitly cast to the bool type.

The main features of the class:
* [Check](https://github.com/DepthRel/Toolkit/blob/d5a71c7d16a3728bb23149a9d81052defcd1f37a/src/Toolkit/Condition.cs#L37)
```csharp
int a = 20;
var result = Condition.Check(a == 10); // will be false
```


* [And](https://github.com/DepthRel/Toolkit/blob/d5a71c7d16a3728bb23149a9d81052defcd1f37a/src/Toolkit/Condition.cs#L49)
```csharp
int a = 10;
int b = 20;
var result = Condition
            .Check(a == 10)
            .And(b == 20); // will be true
```


* [AndNot](https://github.com/DepthRel/Toolkit/blob/d5a71c7d16a3728bb23149a9d81052defcd1f37a/src/Toolkit/Condition.cs#L71)
```csharp
int a = 10;
int b = 20;
var result = Condition
            .Check(a == 10)
            .AndNot(b == 20); // will be false
```


* [Or](https://github.com/DepthRel/Toolkit/blob/d5a71c7d16a3728bb23149a9d81052defcd1f37a/src/Toolkit/Condition.cs#L60)
```csharp
int a = 10;
int b = 20;
var result = Condition
            .Check(a == 10)
            .And(b == 20);
            .Or(b == 5) // will be true
```

* [Not](https://github.com/DepthRel/Toolkit/blob/d5a71c7d16a3728bb23149a9d81052defcd1f37a/src/Toolkit/Condition.cs#L92)
```csharp
int a = 10;
int b = 20;
var result = Condition
            .Check(a == 10)
            .And(b == 20);
            .Or(b == 5)
            .Not() // now it's false
```


* And others