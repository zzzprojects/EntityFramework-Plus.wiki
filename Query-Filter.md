**Filter query with predicate at global, instance or query level. Inheritance and interface are supported.**

**Support**
- Global Filter
- Instance Filter
- Query Filter
- Exclude / Include Filter By Type
- AsNoFilter

_Global Filter_
```csharp
public class EntityContext : DbContext
{
        public EntityContext() : base("MyDatabase")
        {
            // CONFIGURE all your filters for all context
            this.Filter<Customer>(x => x.Where(c => c.IsActive));
        }
        
        public DbSet<Customer> Customers { get; set; }
}

// SELECT * FROM Customer WHERE IsActive = true
var ctx = new EntityContext();
var customer = ctx.Customers.ToList();
```

_Instance Filter_
```csharp
var ctx = new EntityContext();

// CREATE filter
ctx.Filter<Customer>(x => x.Where(c => c.IsActive));

// SELECT * FROM Customer WHERE IsActive = true
var customer = ctx.Customers.ToList();
```

_Query Filter_
```csharp
var ctx = new EntityContext();

// CREATE filter disabled
ctx.Filter<Customer>(custom.EnumValue, x => x.Where(c => c.IsActive), false);

// SELECT * FROM Customer WHERE IsActive = true
var customer = ctx.Customers.Filter(MyEnum.Filter1).ToList();
```

_Exclude / Include Filter By Type_
```csharp
var ctx = new EntityContext();

// CREATE filter disabled
var filter = ctx.Filter<Animal>(x => x.Where(a => a.IsAlive));

// ENABLE filter for cat and dog
filter.Enable(typeof(Cat), typeof(Dog));

// DISABLE filter for cat
filder.Disable<Cat>();

// SELECT * FROM Cat
var cats = ctx.Cats.ToList();

// SELECT * FROM Dogs WHERE IsAlive = true
var dogs = ctx.Dogs.ToList();
```

_AsNoFilter_
```csharp
var ctx = new EntityContext();

// CREATE filter
ctx.Filter<Customer>(x => x.Where(c => c.IsActive));

// SELECT * FROM Customer WHERE IsActive = true
var customers = ctx.Customers.ToList();

// SELECT * FROM Customer
var customers = ctx.Customers.AsNoFilter().ToList();
```