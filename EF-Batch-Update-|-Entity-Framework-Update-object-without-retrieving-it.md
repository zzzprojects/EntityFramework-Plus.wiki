## Contents
- <a href="#introduction">Introduction</a>
- <a href="#features">Features</a>
   - <a href="#batch-update">Batch Update</a>
   - <a href="#batch-size">Batch Size</a>
   - <a href="#batch-delay-interval">Batch Delay Interval</a>
   - <a href="#executing-interceptor">Executing Interceptor</a>
- <a href="#limitations">Limitations</a>
- <a href="#requirements">Requirements</a>
- <a href="#conclusion">Conclusion</a>

## Introduction
Updating using Entity Framework can be very slow if you need to update hundreds or thousands of entities with the same expression. Entities are first loaded in the context before being updated which is very bad for the performance and then are updated one by one which make the update operation even worse.

**EF+ Batch Update** allow to updates multiples rows using an expression in a single database roundtrip and without loading entities in the context.

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

// UPDATE all users which has been inactive for 2 years
ctx.Users.Where(x => x.LastLoginDate < DateTime.Now.AddYears(-2))
         .Update(x => new User() { IsSoftDeleted = 1 });

// UPDATE using a BatchSize
ctx.Users.Where(x => x.LastLoginDate < DateTime.Now.AddYears(-2))
         .Update(x => new User() { IsSoftDeleted = 1 },
                 x => x.BatchSize = 1000);
```

## Features
- <a href="#batch-update">Batch Update</a>
- <a href="#batch-size">Batch Size</a>
- <a href="#batch-delay-interval">Batch Delay Interval</a>
- <a href="#executing-interceptor">Executing Interceptor</a>

### Batch Update
##### Problem
You need to update one or millions of records based on a query criteria and an expression.

##### Solution
The **Update** IQueryable<T> extension methods allow to update rows matching the query criteria with an expression without loading entities in the context.

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

// UPDATE all users which has been inactive for 2 years
ctx.Users.Where(x => x.LastLoginDate < DateTime.Now.AddYears(-2))
         .Update(x => new User() { IsSoftDeleted = 1 });
```

### Batch Size
##### Problem
You need to update millions of records using an expression and need to use a batch size to increase performance.

##### Solution
The **BatchSize** property allow to set the amount of row to update in a single batch.
 - Default Value = 4000

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

ctx.Users.Where(x => x.LastLoginDate < DateTime.Now.AddYears(-2))
         .Update(x => new User() { IsSoftDeleted = 1 },
                 x => x.BatchSize = 1000);
```

### Batch Delay Interval
##### Problem
You need to update millions of records using an expression and need to pause between batches to let other application continuing to perform their CRUD operations.

##### Solution
The **BatchDelayInterval** property allow to set the amount of time (in milliseconds) to wait before starting the next update batch.
 - Default Value = 1000

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

// Pause 2 seconds between every batch
ctx.Users.Where(x => x.LastLoginDate < DateTime.Now.AddYears(-2))
         .Update(x => new User() { IsSoftDeleted = 1 },
                 x => x.BatchDelayInterval = 2000);
```

### Executing Interceptor
##### Problem
You need to log the DbCommand information or changes the CommandText, Connection or Transaction before the batch is executed.

##### Solution
The **Executing** property allow to intercept the DbCommand with an action before being executed.

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

string commandText
ctx.Users.Where(x => x.LastLoginDate < DateTime.Now.AddYears(-2))
         .Update(x => new User() { IsSoftDeleted = 1 },
                 x => { x.Executing = command => commandText = command.CommandText; });
```

## Limitations
Limitations should all be removed in March 2016.
- **DO NOT** support Complex Type
- **DO NOT** support Enum
- **DO NOT** support TPC
- **DO NOT** support TPH
- **DO NOT** support TPT


## Requirements
- EF+ Batch Operations: Full version or Standalone version
- Database Provider: SQL Server, SQL Azure _(More provider will be added in the future)_
- Entity Framework Version: EF5, EF6, EFCore
- Minimum Framework Version: .NET Framework 4

## Conclusion
The **EF+ Batch Update** is the most efficient way to update records using an expression. You drastically improve your application performance by removing the need to retrieve and load entity in your context and by performing a single database roundtrip instead to make one for every record.

Need help getting started? info@zzzprojects.com

We welcome all comments, ideas and suggestions to improve our library.

<a href="https://twitter.com/home?status=Check%20out%20the%20article%20EF%2B%20Batch%20Update%20on%20%23github!%0Ahttps%3A%2F%2Fgithub.com%2Fzzzprojects%2FEntityFramework-Plus%2Fwiki%2FEF-Batch-Update-%257C-Entity-Framework-Update-object-without-retrieving-it" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_twitter.png" alt="Twitter Share"></a>
<a href="https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fgithub.com%2Fzzzprojects%2FEntityFramework-Plus%2Fwiki%2FEF-Batch-Update-%257C-Entity-Framework-Update-object-without-retrieving-it" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_facebook.png" alt="Facebook Share"></a>