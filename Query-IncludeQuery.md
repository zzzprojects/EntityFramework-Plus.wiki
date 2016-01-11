_(Soon Available)_

Entity Framework already support eager loading however the major drawback is you cannot control what will be included. There is no way to load only active item or load only the first 10 comments.

## Features
- Query items

```csharp
var ctx = new EntityContext();

// Load only the first 10 comments
var posts = ctx.Post.IncludeQuery(x => x.Comments.Where(x => x.Take(10));
```

## Limitations
If a comment already exists in the context and you load an associated post, the post will contains this comment even if you do not use the "Include" method since the context know about the relation.

The same side effect will happen if you use EF+ Include, the post will contain the comment even if the comment has not been loaded though the include filter.
