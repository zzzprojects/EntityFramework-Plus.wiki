## Contents
- <a href="#introduction">Introduction</a>
- <a href="#features">Features</a>
   - <a href="#batch-delete">Batch Delete</a>
   - <a href="#batch-deleteasync">Batch DeleteAsync</a>
   - <a href="#batch-size">Batch Size</a>
   - <a href="#batch-delay-interval">Batch Delay Interval</a>
   - <a href="#executing-interceptor">Executing Interceptor</a>
- <a href="#limitations">Limitations</a>
- <a href="#requirements">Requirements</a>
- <a href="#conclusion">Conclusion</a>

## Introduction
Deleting using Entity Framework can be very slow if you need to delete hundreds or thousands of entities. Entities are first loaded in the context before being deleted which is very bad for the performance and then, they are deleted one by one which makes the delete operation even worse.

**EF+ Batch Delete** deletes multiple rows in a single database roundtrip and without loading entities in the context.

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

// DELETE all users inactive for 2 years
var date = DateTime.Now.AddYears(-2);
ctx.Users.Where(x => x.LastLoginDate < date)
         .Delete();

// DELETE using a BatchSize
var date = DateTime.Now.AddYears(-2);
ctx.Users.Where(x => x.LastLoginDate < date)
         .Delete(x => x.BatchSize = 1000);
```

## Features
- <a href="#batch-delete">Batch Delete</a>
- <a href="#batch-deleteasync">Batch DeleteAsync</a>
- <a href="#batch-size">Batch Size</a>
- <a href="#batch-delay-interval">Batch Delay Interval</a>
- <a href="#executing-interceptor">Executing Interceptor</a>

### Batch Delete
##### Problem
You need to delete one or millions of records based on a query criteria.

##### Solution
The **Delete** IQueryable<T> extension methods deletes rows matching the query criteria without loading entities in the context.

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

// DELETE all users
ctx.Users.Delete();

// DELETE all users inactive for 2 years
var date = DateTime.Now.AddYears(-2);
ctx.Users.Where(x => x.LastLoginDate < date)
         .Delete();
```

### Batch DeleteAsync
##### Problem
You need to delete one or millions of records based on a query criteria asynchronously.

##### Solution
The **DeleteAsync** IQueryable<T> extension methods deletes asynchronously rows matching the query criteria without loading entities in the context.

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

// DELETE all users
ctx.Users.DeleteAsync();

// DELETE all users inactive for 2 years
var date = DateTime.Now.AddYears(-2);
ctx.Users.Where(x => x.LastLoginDate < date)
         .DeleteAsync();
```
### Batch Size
##### Problem
You need to delete millions of records and need to use a batch size to increase performance.

##### Solution
The **BatchSize** property sets the amount of rows to delete in a single batch.
 - Default Value = 4000

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.
var date = DateTime.Now.AddYears(-2);
ctx.Users.Where(x => x.LastLoginDate < date)
         .Delete(x => x.BatchSize = 1000);
```

### Batch Delay Interval
##### Problem
You need to delete millions of records but also need to pause between batches to let other applications keep on performing their CRUD operations.

##### Solution
The **BatchDelayInterval** property sets the amount of time (in milliseconds) to wait before starting the next delete batch.
 - Default Value = 0

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

// Pause 2 seconds between every batch
var date = DateTime.Now.AddYears(-2);
ctx.Users.Where(x => x.LastLoginDate < date)
         .Delete(x => x.BatchDelayInterval = 2000);
```

### Executing Interceptor
##### Problem
You need to log the DbCommand information or change the CommandText, Connection or Transaction before the batch is executed.

##### Solution
The **Executing** property intercepts the DbCommand with an action before being executed.

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

string commandText
var date = DateTime.Now.AddYears(-2);
ctx.Users.Where(x => x.LastLoginDate < date)
         .Delete(x => { x.Executing = command => commandText = command.CommandText; });
```

### EF Core InMemory
##### Problem
You want to use BatchDelete with In Memory Testing for EF Core.

##### Solution
Specify a DbContext factory in the BatchDeleteManager to enable BatchDelete with In Memory.
A DbContext factory must be

```csharp
// Options
var db = new DbContextOptionsBuilder();
db.UseInMemoryDatabase();

// Specify InMemory DbContext Factory
BatchDeleteManager.InMemoryDbContextFactory = () => new MyContext(db.Options);

// Use the same code as with Relational Database
var _context = new MyContext(db.Options);
_context.Foos.Delete();
```

## Limitations
Limitations should all be removed by the end of 2016.
- **DO NOT** support Complex Type
- **DO NOT** support Enum
- **DO NOT** support TPC
- **DO NOT** support TPH
- **DO NOT** support TPT


## Requirements
- EF+ Batch Delete: Full version or Standalone version
- Database Provider: SQL Server, SQL Azure _(More provider will be added in a close future)_
- Entity Framework Version: EF5, EF6, EFCore
- Minimum Framework Version: .NET Framework 4

## Conclusion
**EF+ Batch Delete** is the most efficient way to delete records. You drastically improve your application performance by removing the need to retrieve and load entities in your context and by performing a single database roundtrip instead of one for every record.

Need help getting started? info@zzzprojects.com

We welcome all comments, ideas and suggestions to improve our library.

<a href="https://twitter.com/home?status=Check%20out%20the%20article%20EF%2B%20Batch%20Delete%20on%20%23github!%0Ahttps%3A%2F%2Fgithub.com%2Fzzzprojects%2FEntityFramework-Plus%2Fwiki%2FEF-Batch-Delete-%257C-Entity-Framework-Delete-object-without-retrieving-it" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_twitter.png" alt="Twitter Share"></a>
<a href="https://www.facebook.com/sharer/sharer.php?u=https%3A%2F%2Fgithub.com%2Fzzzprojects%2FEntityFramework-Plus%2Fwiki%2FEF-Batch-Delete-%257C-Entity-Framework-Delete-object-without-retrieving-it" target="_blank"><img height="32" src="http://zzzprojects.com/images/share_facebook.png" alt="Facebook Share"></a>