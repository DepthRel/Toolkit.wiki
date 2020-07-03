###### Namespace: [Toolkit](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit).[Contracts](https://github.com/DepthRel/Toolkit/tree/master/src/Toolkit/Contracts)


[Check](https://github.com/DepthRel/Toolkit/blob/master/src/Toolkit/Contracts/Check.cs) - a static class similar to the Contract class, but returns a Boolean value instead of throwing an exception. Useful in places where you need to reduce the code due to a single place verification.

The main features of the class:
* NotNull
```csharp
object obj = new object();
if (Check.NotNull<object>(obj)) // true if obj isn't null
{
}
```


* NotMoreOrEqual
```csharp
int first = 5;
int second = 5;
if (Check.NotMoreOrEqual(first, second)) // true if first is not more and not equal than second
{
}
```


* StringNotNullInorrect
```csharp
string str = "";
if (Check.StringNotNullOrWhiteSpace(str)) // false because str is empty
{
}
```


* And others