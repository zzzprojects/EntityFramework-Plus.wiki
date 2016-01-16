## Contents
- <a href="#introduction">Introduction</a>
- <a href="#features">Features</a>
   - <a href="#ef-query-deferred">EF+ Query Deferred</a>
   - <a href="#ef-query-deferred-execute">EF+ Query Deferred Execute</a>
   - <a href="#ef-query-deferred-execute-async">EF+ Query Deferred Execute Async</a>
- <a href="#real-life-scenarios">Real Life Scenarios</a>
- <a href="#behind-the-code">Behind the code</a>
- <a href="#limitations">Limitations</a>
- <a href="#requirements">Requirements</a>
- <a href="#conclusion">Conclusion</a>

## Introduction
There are two types of IQueryable extension methods:
- Deferred Methods: The query expression is modified but the query is not resolved (Select, Where, etc.).
- Immediate Methods: The query expression is modified and the query is resolved (Count, First, etc.).

However, some third party features like "Query Cache" and "Query Future" cannot be used directly with Immediate Method since the query is already resolved.

**EF+ Query Deferred** provides more flexibility to other features.

```
// Oops! The query is already executed, we cannot cache it.
var count = ctx.Customers.Count();

// Oops! All customers are cached instead of the customer count.
var count = ctx.Customers.FromCache().Count();
```

Here comes in play the deferred query which acts exactly like deferred methods, by modifying the query expression without resolving it.

```
// using Z.EntityFramework.Plus; // Don't forget to include this.
var ctx = new EntitiesContext();

// The count is deferred and cached.
var count = ctx.Customers.DeferredCount().FromCache();
```

**All LINQ IQueryable extension methods and overloads are supported:**
- DeferredAggregate
- DeferredAll
- DeferredAny
- DeferredAverage
- DeferredContains
- DeferredCount
- DeferredElementAt
- DeferredElementAtOrDefault
- DeferredFirst
- DeferredFirstOrDefault
- DeferredLast
- DeferredLastOrDefault
- DeferredLongCount
- DeferredMax
- DeferredMin
- DeferredSequenceEqual
- DeferredSingle
- DeferredSingleOrDefault
- DeferredSum

## Features

### EF+ Query Deferred
Defer the execution of a query which is normally executed to allow some features like Query Cache and Query Future.
```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.
var ctx = new EntitiesContext();

// Query Cache
ctx.Customers.DeferredCount().FromCache();

// Query Future
ctx.Customers.DeferredCount().FutureValue();
```
### EF+ Query Deferred Execute
Execute the deferred query and return the result.
```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.
var ctx = new EntitiesContext();

var countDeferred = ctx.Customers.DeferredCount();
var count = countDeferred.Execute();
```

### EF+ Query Deferred Execute Async
Execute the Deferred query **asynchronously** and return the result.

"ExecuteAsync" methods are available starting from .NET Framework 4.5 and support all the same options than "Execute" methods.
```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.
var ctx = new EntitiesContext();

var countDeferred = ctx.Customers.DeferredCount();
var taskCount = countDeferred.ExecuteAsync();
```

## Real Life Scenarios
EF Query Deferred brings advantages to other third party features:
- Allows to use Immediate Method with EF+ Query Cache.

- Allows to use Immediate Method with EF+ Query Future.

- Allows to use Immediate Method with YOUR own features.

## Behind the code
When a deferred method is used, the query expression is created exactly like a non-deferred method but instead of invoking the execute method from the query provider, a new instance of a class QueryDeferred&lt;TResult&gt; is created using the query and the expression.

The QueryDeferred instance has methods to either execute the expression from the query provider or let a third party library use the object query.

## Limitations
- Entity Framework 7:
   - **DO NOT** support Query Deferred (May be available when EF7 will be more stable)

## Requirements
- EF+ Query Deferred: Full version or Standalone version
- Database Provider: All supported
- Entity Framework Version: EF5, EF6
- Minimum Framework Version: .NET Framework 4

## Conclusion
As we saw, **EF+ Query Deferred** brings considerable advantages to other libraries by letting them use immediate methods without removing any of their features.

Need help getting started? info@zzzprojects.com

We welcome all comments, ideas and suggestions to improve our library.



<a href="https://twitter.com/home?status=Check%20out%20the%20article%20EF%2B%20Query%20Delayed%20on%20%23github!%0Ahttps%3A%2F%2Fgithub.com%2Fzzzprojects%2FEntityFramework-Plus%2Fwiki%2FEF-Query-Deferred-%257C-Entity-Framework-Deferring-Immediate-LINQ-Query-Execution" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_twitter.png" alt="Twitter Share"></a>
<a href="https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fgithub.com%2Fzzzprojects%2FEntityFramework-Plus%2Fwiki%2FEF-Query-Deferred-%257C-Entity-Framework-deferring-immediate-LINQ-query-execution" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_facebook.png" alt="Facebook Share"></a>