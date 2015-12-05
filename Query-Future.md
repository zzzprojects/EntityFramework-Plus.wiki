**Query Future allow to reduce database roundtrip by batching all future queries in the same command.**

All future query are stored in a pending list and when the first future query require a database roundtrip, all query are resolved in the same command instead of making a database roundtrip for every command.

**Support:**

_Future_

```csharp
// GET the states & countries list
var futureCountries = db.Countries.Where(x => x.IsActive).Future();
var futureStates = db.States.Where(x => x.IsActive).Future();

// TRIGGER all pending queries (futureCountries & futureStates)
var countries = futureCountries.ToList();
```

_FutureValue_

```csharp
// GET the number of active customer and the first active customer
var futureCustomerCount = db.Customers.Where(x => x.IsActive).Future(x => x.Count());
var futureFirstCustomer = db.Customer.Where(x => x.IsActive).Future(x => x.First());

// TRIGGER all pending queries (futureCustomerCount & futureCustomer)
Customer firstCustomer = futureFirstCustomer.Value;
```