## var

The var keyword in C# lets the compiler infer the data type of a variable. It is very handy when working with tools like LINQ or used in foreach loops. It helps improve readability of code. It does _not_ make the variable dynamically typed, meaning a string cannot suddenly be an int. Example:

```csharp
var name = "Larry";      // string
var num1 = 1;            // int
var num2 = 2.5;          // double
var num3 = num1 * num2;  // double
```

## yield return



## LINQ

LINQ is a compile time specification that allows queries to be run on data from a wide range of sources, including SQL and XML.

### Basics

LINQ operations work against IEnumerable<T> datatypes, which includes arrays, lists, sets, trees, and database rows. IEnumerable has a function called MoveNext(), which gets called to iterate to the next element in the collection.

Extension methods are used to add functionality to IEnumerable. These methods are static and use _this_ keyword on the parameter being passed in. Example:

```csharp
public static double ToDouble(this string data) {
    double result = double.Parse(data)
    return result;
}
```

The parameter being passed in is the data type we want to add an extension for. The method can now be invoked like it was an instance method.

Using Named Methods, you can pass in a method returning a boolean. Example:

```csharp
IEnumerable<string> filteredList = cities.Where(StartsWithL);

public bool StartsWithL(string name) {
    return name.StartsWith("L");
}
```

This can be further simplified with Anonymous Methods. Example:

```csharp
IEnumerable<string> filteredList = cities.Where(
    cities.Where(delegate(string s)
        { return s.StartsWith("L"); }
);
```

And the simplest with a Lambda Expression. Example:

```csharp
IEnumerable<string> filteredList = cities.Where(s => s.StartsWith("L"));
```

### Func and Action Types

Func and Action can be used to create lambda expressions to be passed into LINQ

Func is delegate type that takes in a parameter(s), T, and returns a value of type TResult. You can use Func to create lambda expressions that can be used by LINQ. The last type declared is always the output. Method bodies can also be used, but they require an explicit return value. Example:

```csharp
Func<int, int> square = x => x * x;
Func<int, int, int> add = (x, y) => x + y;

Func<int, int, int> subtract = (x, y) => {
    int temp = x - y;
    return temp;
};
```

Action is very similar to Func but does not have a return type. Example:

```csharp
Action<string> sayHello = name => Console.WriteLine($"Hello, {name}")
```

### Query vs Method Syntax

The C# compiler will take query syntax and compile down to method syntax. Both support sorting and grouping operations, but there are some things, like Count(), that only method syntax supports.

**Query Syntax**

Query syntax must end in a select statement so LINQ knows what the output data type should be Example:

```csharp
var evens = 
    from number in numbers
    where number % 2 == 0
    select number;
```

**Method Syntax**

Method syntax is written using extension methods. It, unlike query, does not require a select statement at the end. You can add it if you want to however. Example:

```csharp
var evens = numbers.Where(n => n % 2 == 0);

var odds = numbers.Where(n => n % 2 != 0)
                  .Select(n => n);
```

### Creating Custom Filters

Creating a custom filter is quite simple. A simple integration of the Where() clause looks as follows:

```csharp
public static IEnumerable<T> Filter<T>(this IEnumerable<T> source, Func<T, bool> predicate) {
    var result = new List<T>();

    foreach (var item in source) {
        if (predicate(item)) result.Add(item);
    }

    return result;
}
```

This works, but it doesn't operate like the default operators do. This is because they use a yield statement. Example:

```csharp
public static IEnumerable<T> Filter<T>(this IEnumerable<T> source, Func<T, bool> predicate) {
    foreach (var item in source) {
        if (predicate(item)) yield return item;
    }
}
```

Here we can see that we aren't using a list, just returning objects as they meet the criteria from the predicate. Yield will give an item back to the caller that has met the criteria and then continue on with the loop. This is known as deferred execution, which means LINQ will attempt to do the least amount of work possible. The query will only run when it is used in a foreach loop or any operation that forces execution.

_NOTE* It is important to know which operators are lazy and which execute immediately to prevent LINQ from doing too much work_

### Joins, Grouping & Aggragating

**Joins**

Joins in LINQ are similar to how they work in SQL and are structured similar to from statements. Example:

```csharp
var query =
    from car in cars
    join manufacturer in manufacturers
        on car.manufacturer equals manufacturer.name
    orderby car.Combined descending, car.Name ascending
    select new {
        manufacturer.Headquarters,
        car.Name,
        car.Combined
    };
```

_NOTE* LINQ joins only supports equals in queries. You cannot use ==, >=, or <=_ 

Joining using method syntax:

```csharp
var query =
    cars.Join(manufacturers, 
              c => c.Manufacturer,
              m => m.Name,
              (c, m) => {
                  m.Headquarters,
                  c.Name,
                  c.Combined
              }) 
        .OrderByDescending(c => c.Combined)
        .ThenBy(c => c.Name);
```

**Grouping**

When working with queries, you can use query or method syntax. A grouping takes the data and separates it into buckets. On those buckets you can run more aggregates on. Each bucket also has a key that represents the field that was grouped on. Example:

```csharp
var query = 
    from car in cars
    group car by car.Manufacturer;
```

That query be grouped into car manufacturer names. Each bucket can then be further filtered on.

Using an order statement is used as follows:

```csharp
var query = 
    from car in cars
    group car by car.Manufacturer into manufacturer
    orderby manufacturer.Key
    select manufacturer;
```

Using method syntax:

```csharp
var query = 
    cars.GroupBy(c => c.Manufacturer.ToUpper())
        .OrderBy(g => g.Key);
```

**Group Joining**

Query Syntax:

```csharp
var query = 
    from manufacturer in manufacturers
    join car in cars on manufacturer.Name equals car.Manufacturer
        into carGroup
    orderby manufacturer.Name
    select new {
        Manufacturer = manufacturer,
        Car = carGroup
    } into result
    group result by result.Manufacturer.Headquarters;
```

Method syntax:

```csharp
var query = 
    manufacturers.GroupJoin(cars, m => m.Name, c => c.Manufacturer, (m, g) => {
        Manufacturer = m,
        Car = g
    })
    .GroupBy(m => m.Manufacturer.Headquaters);
```

**Aggregations**

LINQ has a few aggregation operations that make data manipulation easier. Example:

```csharp

```