Entity Framework allow to save changes but doesn’t log what change has been made in the Change Tracker. Audit allow to capture every changes made on entities and relations saved to your underling database.

**Support:**
 - Identity
 - All kind of entity/inheritance (Complex Type, TPC, TPH, TPT)
 - All kind of relations (Many to Many, One to Many, One to One, etc.)
 - Audit AutoSaving

```csharp
var ctx = new EntityContext();

// ... ctx changes ...
var audit = new Audit();
ctx.SaveChanges(audit);

// You have now access to all captured informations
var entries = audit.Entries;
foreach(var entry in entries)
{
    foreach(var property in entry.Properties)
    {
    }
}
```

## AutoSave Audit
If an AutoSave action is set, once your context is saved, the code will call this action and save again your context with newly inserted entities.

Want to use EF+ AuditEntry?
```csharp
public class EntityContext : DbContext
{
   // ... context code ...
   public DbSet<AuditEntry> AuditEntries { get; set; }
   public DbSet<AuditEntryProperty> AuditEntryProperties { get; set; }
}

AuditManager.DefaultConfiguration.AutoSaveAction = (context, audit) =>
    (context as EntityContext).AuditEntries.AddRange(audit.Entries);
```
Want to use your own entity?
```csharp
AuditManager.DefaultConfiguration.AutoSaveAction = (context, audit) => {
    // Do whatever you want in your constructor!
    var myCustomEntries = auditEntries.Select(x => new MyCustomEntry(x));
    (context as EntityContext).MyCustomEntries.AddRange(myCustomEntries);
}
```