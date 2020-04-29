## LINQ

LINQ is a compile time specification that allows queries to be run on data from a wide range of sources, including SQL and XML.

LINQ operations work against IEnumerable<T> datatypes, which includes arrays, lists, sets, trees, and database rows. IEnumerable has a function called MoveNext(), which gets called to iterate to the next element in the collection.

Extension methods are used to add functionality to IEnumerable. These methods are static and use _this_ keyword on the parameter being passed in. Example:

```csharp
public static double ToDouble(this string data) {
    double result = double.Parse(data)
    return result;
}
```

The parameter being passed in is the data type we want to add an extension for. The method can now be invoked like it was an instance method.