## FromCache | FromCacheAsync
**Return the result of the query from the cache. If the query is not cached yet, the query is materialized and cached before being returned.** 

```csharp
// The query is cached using default QueryCacheManager options
var countries = ctx.Countries.Where(x => x.IsActive).FromCache();

// (EF5 | EF6) The query is cached for 2 hours
var states = ctx.States.Where(x => x.IsActive).FromCache(DateTime.Now.AddHours(2));

// (EF7) The query is cached for 2 hours without any activity
var options = new MemoryCacheEntryOptions() { SlidingExpiration = TimeSpan.FromHours(2)};
var states = ctx.States.Where(x => x.IsActive).FromCache(options);
```

> Use this method for list that rarely or never changes (ex: countries and states).

## Tags
**Tagging the cache allow to expire common cache entries by calling `expire` on a cache tag**

```csharp
var states = db.States.Where(x => x.IsActive).FromCache("countries", "states");
var stateCount = db.States.Where(x => x.IsActive).DelayedCount().FromCache("countries", "states");

// Expire all cache entry using the "countries" tag
QueryCacheManager.ExpireTag("countries");
```
> Tag allow to refresh data on demand. By example, when an importation has been completed.

## QueryCacheManager

### Cache
**Gets or sets the cache to use for the QueryCacheExtensions methods.**

```csharp
// EF5 | EF6
QueryCacheManager.Cache = MemoryCache.Default;

// EF7
QueryCacheManager.Cache = new MemoryCache(new MemoryCacheOptions());
```

### DefaultCacheItemPolicy | DefaultMemoryCacheEntryOptions
**Gets or sets the default options to use for the QueryCacheExtensions methods when none is specified.**
```csharp
// (EF5 | EF6) The query is cached for 2 hours without any activity
var options = new CacheItemPolicy() { SlidingExpiration = TimeSpan.FromHours(2)};
QueryCacheManager.DefaultCacheItemPolicy = options;

// (EF7) The query is cached for 2 hours without any activity
var options = new MemoryCacheEntryOptions() { SlidingExpiration = TimeSpan.FromHours(2)};
QueryCacheManager.DefaultMemoryCacheEntryOptions = options;
```