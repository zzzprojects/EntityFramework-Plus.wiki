_(AVAILABLE SOON)_

**Filter query with predicate at global, instance or query level.**

**Support**

_Global Filter_
```csharp
// CREATE filter
QueryFilterManager.Filter<Customer>(c => c.IsActive);

// CONFIGURE context
public class EntityContext : DbContext
{
        public EntityContext() : base("MyDatabase")
        {
            // ENABLE all filters
            this.EnableFilter();
        }
        
        public DbSet<Customer> Customers { get; set; }
}

// SELECT * FROM Customer WHERE IsActive = true
var ctx = new EntityContext();
var customer = ctx.Customers.ToList();
```

_Instance Filter_
```csharp
// CREATE filter
QueryFilterManager.Filter<Customer>(c => c.IsActive);

// ENABLE all filters
var ctx = new EntityContext();
ctx.EnableFilter();

// SELECT * FROM Customer WHERE IsActive = true
var customer = ctx.Customers.ToList();
```

_Query Filter_
```csharp
// CREATE filter
QueryFilterManager.Filter<Customer>(c => c.IsActive, false);
QueryFilterManager.Filter<Customer>(custom.EnumValue, c => c.IsActive, false);

// SELECT * FROM Customer WHERE IsActive = true
var ctx = new EntityContext();
var customer = ctx.Customers.Filter().ToList();
var customer = ctx.Customers.Filter(custom.EnumValue).ToList();