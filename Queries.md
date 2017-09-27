# IQuery

EverythingNet has many build in specific search queries and you can access them through the IQuery interface.
You never need to manually instantiate a query because you get it from the Everything class:
```csharp
IEverything everything = new Everything()
IQuery query = everything.Search()
```
As you can see in code above you get a IQuery object by calling `everything.Search()` method.
From this object you can then get access to specific search queries with the following properties:
* INameQueryable Name { get; }
* ISizeQueryable Size { get; }
* IDateQueryable CreationDate { get; }
* IDateQueryable ModificationDate { get; }
* IDateQueryable AccessDate { get; }
* IDateQueryable RunDate { get; }
* IMusicQueryable Music { get; }
* IFileQueryable File { get; }
* IImageQueryable Image { get; }

[Next](Nexturl)