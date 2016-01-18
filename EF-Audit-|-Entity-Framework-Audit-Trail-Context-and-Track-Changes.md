## Contents
- <a href="#introduction">Introduction</a>
- <a href="#features">Features</a>
   - <a href="#ef-audit">EF Audit</a>
   - <a href="#ef-audit-configuration">EF Audit Configuration</a>
   - <a href="#ef-audit-autosave">EF Audit AutoSave</a>
   - <a href="#ef-audit-audittrail-log">EF Audit AuditTrail Log</a>
- <a href="#real-life-scenarios">Real Life Scenarios</a>
- <a href="#behind-the-code">Behind the code</a>
- <a href="#limitations">Limitations</a>
- <a href="#requirements">Requirements</a>
- <a href="#conclusion">Conclusion</a>

## Introduction
Entity Framework do a lot of work for us in the Change Tracker by identifying what should be saved in the database. However, there is some situation where we would like to know which entity or relation has been modified, what was the original value or simply keep a trace of every change in the database.

EF+ Audit allow to get access to captured information entities/relations/properties, to automatically save audit entries in the database or use them as an Audit Trail.

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.
var ctx = new EntityContext();

// ... ctx changes ...

var audit = new Audit();
ctx.SaveChanges(audit);

// Access to all captured information (entities, relations, properties)
var entries = audit.Entries;
foreach(var entry in entries)
{
    foreach(var property in entry.Properties)
    {
    }
}
```

## Features

### EF+ Audit
Captures change tracker information and create AuditEntry and AuditEntryProperty.

Support:
- Identity Column
- All kind of entity/inheritance (Complex Type, TPC, TPH, TPT)
- All kind of relations (Many to Many, One to Many, One to One, etc.)

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.
var ctx = new EntityContext();

// ... ctx changes ...

var audit = new Audit();
ctx.SaveChanges(audit);

// Access to all captured information (entities, relations, properties)
var entries = audit.Entries;
foreach(var entry in entries)
{
    foreach(var property in entry.Properties)
    {
    }
}
```

### EF+ Audit Configuration

##### Include Entity and Relation
Choose what you want to include
- IncludeEntityAdded
- IncludeEntityDeleted
- IncludeEntityModified
- IncludeRelationshipAdded
- IncludeRelationshipDeleted

```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

AuditManager.DefaultConfiguration.IncludeEntityAdded = true;
AuditManager.DefaultConfiguration.IncludeEntityDeleted = true;
AuditManager.DefaultConfiguration.IncludeEntityModified = true;
AuditManager.DefaultConfiguration.IncludeRelationshipAdded = true;
AuditManager.DefaultConfiguration.IncludeRelationshipDeleted= true;
```

##### Include modified or all properties
- IncludePropertyUnchanged
```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

AuditManager.DefaultConfiguration.IncludePropertyUnchanged = false;
```

### EF+ Audit AutoSave
It's possible to save AuditEntry automatically in the database.


```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

public class EntityContext : DbContext
{
   // ... context code ...

   // ADD audit class to your context
   public DbSet<AuditEntry> AuditEntries { get; set; }
   public DbSet<AuditEntryProperty> AuditEntryProperties { get; set; }
}

AuditManager.DefaultConfiguration.AutoSaveAction = (context, audit) =>
    (context as EntityContext).AuditEntries.AddRange(audit.Entries);

... code ...

// Automatically save all captured information in the database.
ctx.SaveChanges(new Audit());
```


Want to use your own mapping?
```csharp
AuditManager.DefaultConfiguration.AutoSaveAction = (context, audit) => {
    // Do whatever you want in your constructor!
    var myCustomEntries = auditEntries.Select(x => new MyCustomEntry(x));
    (context as EntityContext).MyCustomEntries.AddRange(myCustomEntries);
}
```

### EF+ Audit AuditTrail Log
Create a new audit and log capture information
- ToXml()
- ToJSon()
```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.
var ctx = new EntityContext();

// ... ctx changes ...

var audit = new Audit();
ctx.SaveChanges(audit);

var xml = audit.ToXml();
var json = audit.ToJSon();

// LOG information
myLog.Log(json);
```

## Real Life Scenarios

## Behind the code

## Limitations
- Entity Framework 7:
   - **DO NOT** support Audit (May be available when EF7 will be more stable)

## Requirements
- EF+ Query Delayed: Full version or Standalone version
- Database Provider: All supported
- Entity Framework Version: EF5, EF6
- Minimum Framework Version: .NET Framework 4

## Conclusion