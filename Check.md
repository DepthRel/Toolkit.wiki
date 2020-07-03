###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit).[Contracts](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit/Contracts)


[Check](https://github.com/DepthRel/Toolkit/blob/master/src/Toolkit/Contracts/Check.cs) - a static class similar to the Contract class, but returns a Boolean value instead of throwing an exception. Useful in places where you need to reduce the code due to a single place verification.

The main features of the class:
* [NotNull](https://github.com/DepthRel/Toolkit/blob/d5a71c7d16a3728bb23149a9d81052defcd1f37a/src/Toolkit/Contracts/Check.cs#L10)
```csharp
object obj = new object();
if (Check.NotNull<object>(obj)) // true if obj isn't null
{
}
```


* [NotMoreOrEqual](https://github.com/DepthRel/Toolkit/blob/d5a71c7d16a3728bb23149a9d81052defcd1f37a/src/Toolkit/Contracts/Check.cs#L119)
```csharp
int first = 5;
int second = 5;
if (Check.NotMoreOrEqual(first, second)) // true if first is not more and not equal than second
{
}
```


* [StringNotNullOrWhiteSpace](https://github.com/DepthRel/Toolkit/blob/d5a71c7d16a3728bb23149a9d81052defcd1f37a/src/Toolkit/Contracts/Check.cs#L60)
```csharp
string str = "";
if (Check.StringNotNullOrWhiteSpace(str)) // false because str is empty
{
}
```


* And others