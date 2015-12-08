**Delay the execution of a query which is normally executed to allow some features like Query Cache and Query Future.**

```csharp
// Oops! The query is already executed
// We cannot use Query Cache or Query Future features
var count = ctx.Customers.Count();

// Query Cache
ctx.Customers.DelayedCount().FromCache();

// Query Future
ctx.Customers.DelayedCount().FutureValue();

// DelayedQuery
var delayedQuery = ctx.Customers.DelayedCount();
var customerCount = delayedQuery.Execute();
```
**All LINQ extensions and overloads are supported:**
- DelayedAggregate
- DelayedAll
- DelayedAny
- DelayedAverage
- DelayedContains
- DelayedCount
- DelayedElementAt
- DelayedElementAtOrDefault
- DelayedFirst
- DelayedFirstOrDefault
- DelayedLast
- DelayedLastOrDefault
- DelayedLongCount
- DelayedMax
- DelayedMin
- DelayedSequenceEqual
- DelayedSingle
- DelayedSingleOrDefault
- DelayedSum
