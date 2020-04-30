## var

The var keyword in C# lets the compiler infer the data type of a variable. It is very handy when working with tools like LINQ or used in foreach loops. It helps improve readability of code. It does _not_ make the variable dynamically typed, meaning a string cannot suddenly be an int. Example:

```csharp
var name = "Larry";      // string
var num1 = 1;            // int
var num2 = 2.5;          // double
var num3 = num1 * num2;  // double
```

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