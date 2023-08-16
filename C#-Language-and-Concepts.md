[C# Documentation](https://docs.microsoft.com/en-us/dotnet/csharp/)

[.NET Documentation](https://docs.microsoft.com/en-us/dotnet/fundamentals/)

# Contextual Keywords

### [keyword: ref](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/ref)

To pass by reference, C# provides the ref parameter modifier. In the following
example, p and x refer to the same memory locations:

```C#
int x = 8;
Foo(ref x); // Ask Foo to deal directly with x
Console.WriteLine(x); // x is now 9

static void Foo(ref int p) {
  p = p + 1; // Increment p by 1
  Console.WriteLine(p); // Write p to screen
}
```

Now assigning p a new value changes the contents of x. Notice how the ref modifier
is required both when writing and when calling the method. This makes it very
clear what’s going on.

### [keyword: when](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/when)

The when keyword can be used in a catch statement to specify a condition that must be true for the handler for a specific exception to execute. Its syntax is:

```C#
catch (ExceptionType [e]) when (expr)
```

Example:
```C#
...
catch (HttpRequestException e) when (e.Message.Contains("301"))
```

### [keyword: params](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/params)

The params modifier, if applied to the last parameter of a method, allows the
method to accept any number of arguments of a particular type. The parameter type
must be declared as an array, as shown in the following example:

```C#
int total = Sum(1, 2, 3, 4);
Console.WriteLine(total); // 10
// The call to Sum above is equivalent to:
int total2 = Sum(new int[] {1,2,3,4});

int Sum(params int[] ints) {
   int sum = 0;
   for (int i = 0; i < ints.Length; i++)
      sum += ints[i]; // Increase sum by ints[i]
   return sum;
}
```

When you call a method with a params parameter, you can pass in:

A comma-separated list of arguments of the type of the array elements.
An array of arguments of the specified type.
No arguments. If you send no arguments, the length of the params list is zero.

---
# Testing

## **Unit Testing**
.....

The [.NET API Unit Testing Namespace](https://docs.microsoft.com/en-us/dotnet/api/microsoft.visualstudio.testtools.unittesting?view=visualstudiosdk-2022) which is a reference for Classes, Enums and Interfaces for testing.
### **NUnit Framework**

- [TestCaseSource](https://docs.nunit.org/articles/nunit/writing-tests/attributes/testcasesource.html) for dealing with multiple test data objects

## **Moq**

[Moq Documentation](https://github.com/Moq/moq4/wiki/Quickstart)

### Matching Arguments

```C#
// any value
mock.Setup(foo => foo.DoSomething(It.IsAny<string>())).Returns(true);


// any value passed in a `ref` parameter (requires Moq 4.8 or later):
mock.Setup(foo => foo.Submit(ref It.Ref<Bar>.IsAny)).Returns(true);


// matching Func<int>, lazy evaluated
mock.Setup(foo => foo.Add(It.Is<int>(i => i % 2 == 0))).Returns(true); 


// matching ranges
mock.Setup(foo => foo.Add(It.IsInRange<int>(0, 10, Range.Inclusive))).Returns(true); 


// matching regex
mock.Setup(x => x.DoSomethingStringy(It.IsRegex("[a-d]+", RegexOptions.IgnoreCase))).Returns("foo");
```

### **SetupSequence**
Setting up a member to return different values / throw exceptions on sequential calls:

```C#
var mock = new Mock<IFoo>();
mock.SetupSequence(f => f.GetCount())
    .Returns(3)  // will be returned on 1st invocation
    .Returns(2)  // will be returned on 2nd invocation
    .Returns(1)  // will be returned on 3rd invocation
    .Returns(0)  // will be returned on 4th invocation
    .Throws(new InvalidOperationException());  // will be thrown on 5th invocation
```

### **Callbacks**
[Using Callbacks with Moq](http://www.blackwasp.co.uk/MoqCallbacks.aspx)

https://makolyte.com/moq-how-to-use-callback-to-capture-parameters-passed-to-mocked-methods/

---

# Parallel & Asynchronous Programming

## Reading References

[Async programming overview](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/async/)

[Task-based asynchronous pattern (TAP)](https://docs.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/task-based-asynchronous-pattern-tap)

[Task based async programming and the Task Parallel Library](https://docs.microsoft.com/en-us/dotnet/standard/parallel-programming/task-based-asynchronous-programming)

## Async Programming vs Parallel Programming
- An asynchronous operation occurs in parallel, the difference is that in an async operation, you subscribe to when the operation completes.

### Getting Result - Async Operation
- Calling `Task.Result` or `Task.Wait` is the wrong approach in an async operation - this will block the thread until result is available, potentially causing a deadlock
- Instead, we use `await` keyword, which will pause execution of the method until a result is available, without blocking the calling thread.

```C#
Task<string> asynchronousOperation = GetStringAsync();

string result = await asynchronousOperation;
```

**Example**
```C#
public async Task < ActionResult > Index() {

  using(var client = new HttpClient()) {
    var responseTask = client.GetAsync($"{API_URL}/MSFT");

    var response = await responseTask;

    var content = await response.Content.ReadAsStringAsync();

    var data = JsonConvert.DeserializeObject < IEnumerable < StockPrice >> (content);

    return View(data);
  }
}
```
### Continuations with Async & Await
- The `await` keyword introduces a continuation allowing you to resume the original thread that called the asynchronous operation
  - It gives you a potential result
  - It validates the success of the operation by rethrowing `Task` exception -- unless method is `async void`, where exceptions can't be caught since these kinds of methods can't be awaited
- Code before and after the `await` keyword is executed on the calling thread

### Creating Asynchronous Methods
- `Task` represents an async operation without a return value
  - Methods marked with `async Task` will have a `Task` returned without explicitly returning anything
- `Task<T>` represents an async operation with a return value
- `Task` returned from async method is a reference to the operation, its result or potential errors

```C#
private async void Search_Click(object sender, RoutedEventArgs e) {
  BeforeLoadingStockData();

  var getStocksTask = GetStocksAsync();

  await getStocksTask;

  AfterLoadingStockData();
}

private async Task GetStocksAsync() {
  try {
    var store = new DataStore();
    var responseTask = store.GetStockPrices(StockIdentifier.Text);
    Stocks.ItemsSource = await responseTask;
  } catch (Exception ex) {
    Notes.Text = ex.Message;
  }
}
```

### Handling Exceptions Asynchronously
- The `await` keyword will re-throw exceptions that occur inside the `Task`
- Rethrowing the exceptions sets the `Task` representing the method to faulted with an exception

## **Task Parallel Library**

### Task
- Represents a single asynchronous operation
- Can do the following:
  - Execute work on a different thread
  - Get the result from the async operation
  - Subscribe to when the operation is done by introducing a continuation
  - Alert you if there was an exception

```C#
// Queue anonymous method on the thread pool for execution
Task.Run(() => { /* operation */})

// Queue this method on the thread pool for execution
Task.Run(SomeMethod);

// Returns an object
Task < T > task = Task.Run < T > (() => {});

Task task = Task.Run(() => {});
```

### Async Operations Using Task

<a id="async1"></a>
```C#
private async void Search_Click(object sender, RoutedEventArgs e)
{

    try
    {
        BeforeLoadingStockData();

        await Task.Run(() =>
        {
            var lines = File.ReadAllLines("StockPrices_Small.csv");

            var data = new List<StockPrice>();

            foreach (var line in lines.Skip(1))
            {
                var price = StockPrice.FromCSV(line);

                data.Add(price);
            }

            Dispatcher.Invoke(() =>
            {
                Stocks.ItemsSource = data.Where(sp => sp.Identifier == StockIdentifier.Text);
            });
        });
    }
    catch (Exception ex)
    {
        Notes.Text = ex.Message;
    }
    finally
    {
        AfterLoadingStockData();
    }

}
```
### Continuations with TPL

- Continuations using `ContinueWith` do NOT execute on the original thread
- Calling **Result** property on a task in not a problem as long as it has finished the asynchronous operation
- A continuation returns a task that can be chained with multiple continuations once task is complete

```C#
var task = Task.Run(() => {});

// Continuation which will run when "task" has finished. Does not execute on the original thread
var continuationTask = task.ContinueWith((theTaskThatCompleted) => {});
```

- This is an alternative approach to [Example](#async1) to subscribe to asynchronous operations 
- **async & await** is much more streamlined, and continuations operate on the original thread

Example

```C#
private void Search_Click(object sender, RoutedEventArgs e)
{

    try
    {
        BeforeLoadingStockData();

        var loadLinesTask = Task.Run<IEnumerable<string>>(() =>
        {
            var lines = File.ReadLines("StockPrices_Small.csv");

            return lines;
        });

        var processStocksTask = loadLinesTask.ContinueWith((completedTask) => {
            var lines = completedTask.Result;

            var data = new List<StockPrice>();

            foreach (var line in lines.Skip(1))
            {
                var price = StockPrice.FromCSV(line);

                data.Add(price);
            }
        });

        processStocksTask.ContinueWith(_ => {
            Dispatcher.Invoke(() =>
            {
                AfterLoadingStockData();
            });
        });

    }
    catch (Exception ex)
    {
        Notes.Text = ex.Message;
    }
    finally
    {
        AfterLoadingStockData();
    }

}
```

### **Nested Asynchronous Operations**
...





---

# Create and Use Types

## Value vs. Ref Types

- Class variables are managed by reference
- Struct variables are managed by value

```C#
using System;

namespace LISTING_2_1_Value_and_reference_types
{
    class Program
    {
        struct StructStore
        {
            public int Data { get; set; }
        }

        class ClassStore
        {
            public int Data { get; set; }
        }

        static void Main(string[] args)
        {
            StructStore xs, ys;
            ys = new StructStore();
            ys.Data = 99;
            xs = ys;
            xs.Data = 100;
            Console.WriteLine("xStruct: {0}", xs.Data);
            Console.WriteLine("yStruct: {0}", ys.Data);

            ClassStore xc, yc;
            yc = new ClassStore();
            yc.Data = 99;
            xc = yc;
            xc.Data = 100;
            Console.WriteLine("xClass: {0}", xc.Data);
            Console.WriteLine("yClass: {0}", yc.Data);

            Console.ReadKey();
        }
    }
}
```

Output

```C#
xStruct: 100
yStruct: 99
xClass: 100
yClass: 100
```

## **Value Types**

## [Tuple types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-tuples)

The tuples feature provides concise syntax to group multiple data elements in a lightweight data structure. The following example shows how you can declare a tuple variable, initialize it, and access its data members:

```C#
var xs = new[] { 4, 7, 9 };
var limits = FindMinMax(xs);
Console.WriteLine($"Limits of [{string.Join(" ", xs)}] are {limits.min} and {limits.max}");
// Output:
// Limits of [4 7 9] are 4 and 9

var ys = new[] { -9, 0, 67, 100 };
var (minimum, maximum) = FindMinMax(ys);
Console.WriteLine($"Limits of [{string.Join(" ", ys)}] are {minimum} and {maximum}");
// Output:
// Limits of [-9 0 67 100] are -9 and 100

(int min, int max) FindMinMax(int[] input)
{
    if (input is null || input.Length == 0)
    {
        throw new ArgumentException("Cannot find minimum and maximum of a null or empty array.");
    }

    var min = int.MaxValue;
    var max = int.MinValue;
    foreach (var i in input)
    {
        if (i < min)
        {
            min = i;
        }
        if (i > max)
        {
            max = i;
        }
    }
    return (min, max);
}
```

### **Anonymous Types**

- An anonymous type is a simple class created by the compiler on the fly to store a set
  of values

```C#
var dude = new { Name = "Bob", Age = 23 };
```

- A method cannot (usefully) return an anonymously typed object, because it is illegal
  to write a method whose return type is var. Insted use `object` or `dynamic`

```C#
dynamic Foo() => new { Name = "Bob", Age = 30 };
```

## **Structures**

Structures can contain methods, data values, properties and can have constructors. When comparing a structure with a class (which can also contain methods, data values, properties, and constructors) there are some differences between the classes and structures:

- The constructor for a structure must initialize all the data members in the structure. Data
  members cannot be initialized in the structure.
- It is not possible for a structure to have a parameterless constructor. it is possible for a structure to be created by calling a parameterless constructor
  on the structure type (eg. array), in which case all the elements of the structure are set to the default
  values for that type (numeric elements are set to zero and strings are set to null).
- It is not possible to create a structure by extending a parent structure object.

## Enums

Enumerated types are used in situations where the programmer wants to specify a range of
values that a given type can have. For example, in the computer game you may want to
represent three states of an alien: sleeping, attacking, or destroyed. You can use an integer
variable to do this and adopt the convention that: the value 0 means sleeping, 1 means
attacking, and 2 means destroyed

Unless specified otherwise, an enumerated type is based on the int type and the
enumerated values are numbered starting at 0. You can modify this by adding extra information
to the declaration of the enum.
You would do this if you want to set particular values to be used in JSON and XML files
when enumerated variables are stored. The code here creates an AlienState enum that is
stored in a byte type, and has the given values for sleeping, attacking, and destroyed.

```C#
enum AlienState:
  byte {
    Sleeping = 1,
      Attacking = 2,
      Destroyed = 4
  };
```

Casting used to obtain numeric value held in an enum variable

## **Reference Types**

## [Record](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

A record is a special kind of class that’s designed to work well with immutable (readonly)
data. Its most useful feature is nondestructive mutation; however, records are
also useful in creating types that just combine or hold data. In simple cases, they
eliminate boilerplate code while honoring the equality semantics most suitable for
immutable types.

A record definition is like a class definition, and can contain the same kinds of
members, including fields, properties, methods, and so on. Records can implement
interfaces and subclass other records (but not classes).

```C#
record Point
{
   public Point (double x, double y) => (X, Y) = (x, y);
   public double X { get; init; }
   public double Y { get; init; }
}
```


## **Generic Types**

[Generics MS Docs](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/generic-type-parameters)

- A generic type declares type parameters—placeholder types to be filled in by the
consumer of the generic type, which supplies the type arguments
- Generic types are used extensively in C# collections, such as with the List and
Dictionary classes. They allow you to create a List of any type of data, or a
Dictionary of any type, indexed on any type.

<a id="2-6"></a>

```C#
using System;

class Program {
  class MyStack <T> where T: class {
    int stackTop = 0;
    T[] items = new T[100];

    public void Push(T item) {
      if (stackTop == items.Length)
        throw new Exception("Stack full");
      items[stackTop] = item;
      stackTop++;
    }

    public T Pop() {
      if (stackTop == 0)
        throw new Exception("Stack empty");
      stackTop--;
      return items[stackTop];
    }
  }

  static void Main(string[] args) {
    MyStack < string > nameStack = new MyStack < string > ();
    nameStack.Push("Rob");
    nameStack.Push("Mary");
    Console.WriteLine(nameStack.Pop());
    Console.WriteLine(nameStack.Pop());
    Console.ReadKey();
  }
}

```

## **Generic Methods**
A generic method declares type parameters within the signature of a method. With generic methods, many fundamental algorithms can be implemented in a general-purpose way. Here is a generic method that swaps the contents of two variables of any type T:

```C#
static void Swap<T> (ref T a, ref T b) {
  T temp = a;
  a = b;
  b = temp;
}
```

Generally, there is no need to supply type arguments to a generic method, because
the compiler can implicitly infer the type. If there is ambiguity, generic methods can
be called with type arguments as follows:

```C#
Swap<int> (ref x, ref y);
```
Within a generic type, a method is not classed as generic unless it introduces type
parameters (with the angle bracket syntax). The Pop method in our generic stack
merely uses the type’s existing type parameter, T, and is not classed as a generic
method.

Methods and types are the only constructs that can introduce type parameters.
Properties, indexers, events, fields, constructors, operators, and so on cannot
declare type parameters, although they can partake in any type parameters already
declared by their enclosing type

## Generic Constraints

[new generic Constraint](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/new-constraint)

[where generic Constraint](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint)

- Referring to [Example](#2-6), `MyStack` can hold any type of data.
- If you want to restrict it to only
  store reference types you can add a constraint on the possible types that T can represent

```C#
class MyStack<T> where T:class
```

Other constraints that can be used are listed below:

| Constraint                  | Behaviour                                                                                                                           |
| :-------------------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| where T : class             | The type T must be a reference type                                                                                                 |
| where T : struct            | The type T must be a value type.                                                                                                    |
| where T : new()             | The type T must have a public, parameterless, constructor. Specify this constraint last if you are specifying a list of constraints |
| where T : \<base class>     | The type T must be of type base class or derive from base class.                                                                    |
| where T : \<interface name> | The type T must be or implement the specified interface. You can specify multiple interfaces.                                       |
| where T : unmanaged         | The type T must not be a reference type or contain any members which are reference types.                                           |

## Generic Interfaces

### **Variant Generic Interfaces**

[Creating Variant Generic Interfaces](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/creating-variant-generic-interfaces#:~:text=Covariance%20allows%20interface%20methods%20to,specified%20by%20the%20generic%20parameters.)

```C#
    public interface IModelMapper <out T, in TU>
    {
        public IEnumerable<T> MapMultiple(IEnumerable<TU> results, bool queryBool = false);

        public T MapSingle(TU result, bool queryBool = false);

        public T MapModel(TU result, bool queryBool = false);
    }
```

## Covariance and Contravariance

[MS Doc Covariance and Contravariance](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/)

Example that shows Variance and Covariance in method and parameter delegates:

```C#
private async Task<Tout> GetValueAsync<Tin, Tout>(
    string cacheKey, Func<Task<Tin>> requestFunc, Func<Tin, Tout> getter, Func<Tin, Tin> sorter = null)
{
    Tout value;

    if (_localCache.TryGetValue(cacheKey, out dynamic cachedValue))
    {
        return cachedValue;
    }

    Tin response = await requestFunc().ConfigureAwait(false);

    if (sorter != null)
    {
        response = sorter(response);
    }

    value = getter(response);
    if (value == null)
    {
        throw new InvalidOperationException($"{nameof(value)} cannot be null.");
    }

    _localCache.Add(cacheKey, value);

    return value;
}
```

---

## **Constructors**

- Can perform validation of parameters to ensure objects have valid info.
- Could throw an exception if object created will have invalid values

```C#
class Alien {
  public int X;
  public int Y;
  public int Lives;
  public Alien(int x, int y) {
    if (x < 0 || y < 0)
      throw new ArgumentOutOfRangeException("Invalid position");
    X = x;
    Y = y;
    Lives = 3;
  }
}
```

## Static Constructors

- This is called once before the creation of the
  very first instance of the class.
- A static constructor is a good place to load resources and initialize values that will be used
  by instances of the class. This can include the values of static members of the class

## Static Variables

- A static variable is a member of a type, but it is not created for each instance of a type
- As an example of a situation where static is useful, you may decide that you want to set a
  maximum for the number of lives that an Alien is allowed to have. This is
  a value that should be stored once for all aliens. A static variable is a great place to store such a
  value, since it will be created once for all class instances
- To make a `static` variable constant, must use `const` keyword or `readonly` keyword

```C#
class Alien {
  public static int Max_Lives = 99;
  public int X;
  public int Y;
  public int Lives;
  public Alien(int x, int y, int lives) {
    if (x < 0 || y < 0)
      throw new Exception("Invalid position");
    if (lives > Max_Lives)
      throw new Exception("Invalid lives");
    X = x;
    Y = y;
    Lives = lives;
  }
}
```

## **Methods**

## Extension Methods

- Provide a way in which behaviors can be added to a class without
  needing to extend the class itself.
- Extension methods are defined as static methods but are called by using instance method syntax.
- Their first parameter specifies which type the method operates on. The parameter is preceded by the `this` modifier.
- Extension methods are only in scope when you explicitly import the namespace into your source code with a using directive.
- An extension method can never
  be used to replace an existing method in a class

```C#
using System;

namespace ExtensionMethods
{
    public static class MyExtensions
    {
        public static int LineCount(this string str)
        {
            return str.Split(new char[] { '\n' },
                             StringSplitOptions.RemoveEmptyEntries).Length;
        }
    }
}

namespace LISTING_2_13_Extension_method
{
    using ExtensionMethods;

    class Program
    {
        static void Main(string[] args)
        {
            string text = @"A rocket explorer called Wright,
Once travelled much faster than light,
He set out one day,
In a relative way,
And returned on the previous night";
            Console.WriteLine(text.LineCount());
            Console.ReadKey();
        }
    }
}
```

## Named Parameters

```C#
static int ReadValue(
  int low, // lowest allowed value
  int high, // highest allowed value
  string prompt // prompt for the user
) {
  // method body...
}

...

x = ReadValue(low:1, high:100, prompt: "Enter your age: ");
```

## Optional Parameters

- Parameters must be provided after all of the required ones.

```C#
static int ReadValue(
  int low, // lowest allowed value
  int high, // highest allowed value
  string prompt = "" // prompt for the user
) {
  // method body...
}

...

x = readValue(25, 100);
```

## Indexed Properties

- Indexing mechanism to provide indexed property values

```C#
using System;

namespace LISTING_2_16_Indexed_properties
{
    class IntArrayWrapper
    {
        // Create an array to store the values
        private int[] array = new int[100];

        // Decleare an indexer property
        public int this[int i]
        {
            get { return array[i]; }
            set { array[i] = value; }
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            IntArrayWrapper x = new IntArrayWrapper();

            x[0] = 99;

            Console.WriteLine(x[0]);

            Console.ReadKey();
        }
    }
}
```

## **Overloading and Overriding**

## Overloading

## Overriding

- Only methods that have been marked as `virtual` in the
  parent class can be overridden.
- In the child class, overriden method marked as `override`
- If a another child class inherits the first child class (now a parent class of the second child class), we can use the `base` keyword in child class to call a method in the parent class

```C#
class PrePaidInvoice: Invoice {
  public override void DoPrint() {
    base.DoPrint();
    Console.WriteLine("Hello from DoPrint in PrePaidInvoice");
  }
}
```

---

## **Boxing and Unboxing**

- Value to reference type &rarr; boxing
- Reference to value type &rarr; unboxing
  -Each built-in C# value type (
  int, float
  etc) has a matching C# type called its interface type to which it is converted when boxing is performed. Example, the interface type
  for int is int32.

```C#
  class Program {
    static void Main(string[] args) {
      // the value 99 is boxed into an object
      object o = 99;
      // the boxed object is unboxed back into an int
      int oVal = (int) o;
      Console.WriteLine(oVal);
      Console.ReadKey();
    }
  }
```

## Covert Types with System.Convert

- The System.Convert class provides a set of static methods that can be used to perform type
  conversion between .NET types.

Example

```C#
int myAge = Convert.ToInt32("21");
```

The convert method will throw an exception if the string provided cannot be converted into
an integer.

## Dyanamic Types

- The keyword
  `dynamic` is used to identify items for which the C# compiler should suspend static type
  checking. The compiler will then generate code that works with the items as described, without
  doing static checking to make sure that they are valid. Note that this doesn’t mean that a
  program using dynamic objects will always work; if the description is incorrect the program
  will fail at run time
- A variable declared as dynamic is allocated a type that is inferred from the context in which
  it is used.

Example

```C#
            dynamic d = 99;
            d = d + 1;
            Console.WriteLine(d);

            d = "Hello";
            d = d + " Rob";
            Console.WriteLine(d);

            dynamic person = new ExpandoObject();

            person.Name = "Rob Miles";
            person.Age = 21;

            Console.WriteLine("Name: {0} Age: {1}", person.Name, person.Age);

            Console.ReadKey();
```

## Expando Object

[MS Docs - Expando Object](https://docs.microsoft.com/en-us/dotnet/api/system.dynamic.expandoobject?view=net-6.0)

- The `ExpandoObject` class allows a program to dynamically add properties to an object.
- A program can add ExpandoObject properties to an ExpandoObject to create nested
  data structures. An ExpandoObject can also be queried using LINQ and can exposes the
  IDictionary interface to allow its contents to be queried and items to be removed.
  ExpandoObject is especially useful when creating data structures from markup languages,
  for example when reading a JSON or XML document.

Example

```C#
dynamic person = new ExpandoObject();

person.Name = "Rob Miles";
person.Age = 21;

Console.WriteLine("Name: {0} Age: {1}", person.Name, person.Age);
```

---

# **Encapsulation**

## Access Modifiers

- `private`, `public`, `protected`

## Encapsulation through properties

Example

```C#
    class Customer
    {
        private string _nameValue;

        public string Name
        {
            get
            {
                return _nameValue;
            }
            set
            {
                if (value == "")
                    throw new Exception("Invalid customer name");

                _nameValue = value;
            }
        }
    }
```

- private data member \_nameValue holds the value of the
  name that is being managed by the property. This value is called the backing value of the
  property. If you just want to implement a class member as a property, but don’t want to get
  control when the property is accessed, you can use auto-implemented properties.
- The statement here creates an integer property called Age. The C# compiler automatically creates the backing
  values. If you want to add get and set behaviors and your own backing value later, you can do
  this.

```C#
public int Age {get; set;}
```

## Encapsulation through Accessor Method

```C#

    class BankAccount
    {
        private decimal _accountBalance = 0;

        public void PayInFunds(decimal amountToPayIn)
        {
            _accountBalance = _accountBalance + amountToPayIn;
        }

        public bool WithdrawFunds(decimal amountToWithdraw)
        {
            if (amountToWithdraw > _accountBalance)
                return false;

            _accountBalance = _accountBalance - amountToWithdraw;
            return true;
        }

        public decimal GetBalance()
        {
            return _accountBalance;
        }
    }
```

## Default Access Modifier

- Default access to a member is `private`
- Must explicitly state `public` to make it visible outside the type

### Protected access

- The `protected` access modifier makes a class member useable in any classes that extend the parent (base) class in which the member is declared

### Internal access

- The `internal` access modifier will make a member of a type accessible within the assembly
  in which it is declared. You can regard an assembly as the output of a C# project in Visual
  Studio. It can be either an executable program (with the language extension .exe) or a library of
  classes (with the language extension .dll). Internal access is most useful when you have a large
  number of cooperating classes that are being used to provide a particular library component.
  These classes may want to share members which should not be visible to programs that use the
  library. Using the access modifier internal allows this level of sharing.

### Readonly access

- The `readonly` access modifier will make a member of a type read only. The value of the
  member can only be set at declaration or within the constructor of the class.

## Encapsulation using explicit interface implementation

- When a class implements an interface it contains methods with signatures that match the
  ones specified in the interface. You can use an explicit interface implementation to make
  methods implementing an interface only visible when the object is accessed via an interface
  reference.
- You can achieve this by making the
  implementation of the printing methods explicit, thus adding the interface name to the declaration of the method body.

Example

```C#
    interface IPrintable
    {
        string GetPrintableText(int pageWidth, int pageHeight);
        string GetTitle();
    }

    class Report : IPrintable
    {
        string IPrintable.GetPrintableText(int pageWidth, int pageHeight)
        {
            return "Report text to be printed";
        }

        string IPrintable.GetTitle()
        {
            return "Report title to be printed";
        }
    }
```

Interface methods not exposed

<img width="322" alt="image" src="https://user-images.githubusercontent.com/48065693/155901775-ae25b220-8177-44fe-9e47-be6fd63bc46e.png">

Interface methods exposed

![image](https://user-images.githubusercontent.com/48065693/155901800-d484da1e-4454-4aeb-9e99-a67f77abddd4.png)

## Resolve duplicate method signatures by using explicit implementation

- Sometimes a class may implement multiple interfaces, in which case it
  must contain all the methods defined in all the interfaces. This can lead to problems, in that two
  interfaces might contain a method with the same name
- Use explicit implementation to overcome this

```C#
    interface IPrintable
    {
        string GetPrintableText(int pageWidth, int pageHeight);
        string GetTitle();
    }

    interface IDisplay
    {
        string GetTitle();
    }

    class Report : IPrintable, IDisplay
    {
        string IPrintable.GetPrintableText(int pageWidth, int pageHeight)
        {
            return "Report text to be printed";
        }

        string IPrintable.GetTitle()
        {
            return "Report title to be printed";
        }

        string IDisplay.GetTitle()
        {
            return "Report title to be displayed";
        }
    }
```

---

# Create and Implement Class Hierarchy

## Designing Software Components and Interface

- An interface in a C# program specifies how a software component could be used by another
  software component. So, instead of starting to build an application by designing classes. you
  should instead be thinking about describing their interfaces (what each software component
  will do). How the component performs its function can be encapsulated inside the component

- Benefit is "decoupling" of class that utilizes an object that implements an interface

Example

```C#
    interface IPrintable
    {
        string GetPrintableText(int pageWidth, int pageHeight);
        string GetTitle();0
    }
    class Report : IPrintable
    {
        public string GetPrintableText(int pageWidth, int pageHeight)
        {
            return "Report text";
        }

        public string GetTitle()
        {
            return "Report title";
        }
    }

    class ConsolePrinter
    {
        public void PrintItem(IPrintable item)
        {
            Console.WriteLine(item.GetTitle());
            Console.WriteLine(item.GetPrintableText(pageWidth: 80, pageHeight: 25));
        }
    }
```

Printer is **decoupled** from object being printed

- Consider classes in terms of they can do rather than what they are, by implementing and designing interfaces
- Create reference variables that refer to objects in terms of interfaces they implement rather than the particular type they are

```C#
IAccount account = new BankAccount ();
account.PayInFunds(50);
Console.WriteLine("Balance: " + account.GetBalance());
```

## Inheritance from base class

- A class hierarchy is used when you have an application that must manipulate items that are
  part of a particular group

### **The is and as operators**

- The `is` operator determines if the type of a given object is in a particular class
  hierarchy or implements a specified interface

```
if (x is IAccount)
Console.WriteLine("this object can be used as an account");
```

The `as` operator takes a reference and a type and returns a reference of the given type, or
`null` if the reference cannot be made to refer to the object.

```
IAccount y = x as IAccount;
```

- A cast will throw an exception if it can't be performed
- using `as` will let it return null instead

## Overriding methods

Example

````C#
Example

```C#
    public interface IAccount
    {
        void PayInFunds(decimal amount);
        bool WithdrawFunds(decimal amount);
        decimal GetBalance();
    }

    public class BankAccount : IAccount
    {
        protected decimal _balance = 0;

        public virtual bool WithdrawFunds(decimal amount)
        {
            if (_balance < amount)
            {
                return false;
            }
            _balance = _balance - amount;
            return true;
        }

        void IAccount.PayInFunds(decimal amount)
        {
            _balance = _balance + amount;
        }

        decimal IAccount.GetBalance()
        {
            return _balance;
        }
    }

    public class BabyAccount : BankAccount, IAccount
    {
        public override bool WithdrawFunds(decimal amount)
        {
            if (amount > 10)
            {
                return false;
            }

            if (_balance < amount)
            {
                return false;
            }
            _balance = _balance - amount;
            return true;
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            IAccount b = new BabyAccount();
            b.PayInFunds(50);
            if (b.WithdrawFunds(10))
                Console.WriteLine("Withdraw succeeded");
            else
                Console.WriteLine("Withdraw failed");

            Console.ReadKey();
        }
    }
````

- The C# compiler needs to know if a method is going to be overridden. This is because it
  must call an overridden method in a slightly different way from a “normal” one. Done by assinging `virtual` keyword to method that will be overriden in child classes
- The C# language does not allow the overriding of explicit implementations of interface
  methods.

## Using base method

Example

```C#
    public class BabyAccount : BankAccount, IAccount
    {
        public override bool WithdrawFunds(decimal amount)
        {
            if (amount > 10)
            {
                return false;
            }
            else
            {
                return base.WithdrawFunds(amount);
            }
        }
    }
```

## Replacing methods in base classes

- replace a method in a base class by simply creating a new method in
  the child class. No overriding, just supply a new version of
  the method.
- replacement method is not able to use `base` keyword

```C#
public class BabyAccount: BankAccount, IAccount
{
  public new bool WithdrawFunds(decimal amount) {
    if (amount > 10) {
      return false;
    }
    if (_balance < amount) {
      return false;
    }
    _balance = _balance - amount;
    return true;
  }
}
```

## Stopping overriding

- You can only seal an overriding method and sealing a method does not prevent a child class
  from replacing a method in a parent.
- You can also mark a class as sealed. This means
  that the class cannot be extended, so it cannot be used as the basis for another class

```C#
public sealed class BabyAccount : CustomerAccount,IAccount
{
  .....
}
```

## Constructors and class heirachies

- Creating a child class instance
  involves creating an instance of the base class aka. invokes constructor of base class

```C#
public class BabyAccount: BankAccount, IAccount
{
  public BabyAccount(int initialBalance): base(initialBalance) {}
}
```

## Abstract methods and classes

- Overriding can be used to force a set of behaviors on items in a class hierarchy.
- `abstract` keyword is used on a method or class variable in the base class, which has to be overriden in child classes

## Abstract classes and interfaces

- abstract classes are different in that they can contain fully implemented methods
  alongside the abstract ones. This can be useful because it means you don’t have to repeatedly
  implement the same methods in each of the components that implement a particular interface.
- A class can only inherit from one parent, so it can only pick up the behaviors of one class.
- Some languages support multiple inheritance, where a class can inherit from multiple parents.
  C# does not allow this.

## References in class hierarchies

- Reference to a base class in a class hierarchy can refer to an instance of any of the classes that
  inherits from that base class.
- However, the reverse is not true. This is because the child class
  may have added extra behaviors to the parent class
- Preferred to manage references to objects in terms of the interfaces than
  the type of the particular object. This is much more flexible, in that you’re not restricted to a
  particular type of object when developing the code

---

# .NET Interfaces

## IComparable

- The `IComparable` interface is used by .NET to determine the ordering of objects when they
  are sorted

```C#
public interface IComparable {
  //
  // Summary:
  // Compares the current instance with another object of the same type and returns
  // an integer that indicates whether the current instance precedes, follows, or
  // occurs in the same position in the sort order as the other object.
  //
  // Parameters:
  // obj:
  // An object to compare with this instance.
  //
  // Returns:
  // A value that indicates the relative order of the objects being compared. The
  // return value has these meanings: Value Meaning Less than zero This instance precedes
  // obj in the sort order. Zero This instance occurs in the same position in the
  // sort order as obj. Greater than zero This instance follows obj in the sort order.
  //
  // Exceptions:
  // T:System.ArgumentException:
  // obj is not the same type as this instance.
  int CompareTo(object obj);
}
```

Example:

```C#
    public interface IAccount
    {
        void PayInFunds(decimal amount);
        bool WithdrawFunds(decimal amount);
        decimal GetBalance();
    }

    public class BankAccount : IAccount, IComparable
    {
        private decimal balance;

        public virtual bool WithdrawFunds(decimal amount)
        {
            if (balance < amount)
            {
                return false;
            }
            balance = balance - amount;
            return true;
        }

        void IAccount.PayInFunds(decimal amount)
        {
            balance = balance + amount;
        }

        decimal IAccount.GetBalance()
        {
            return balance;
        }

        public int CompareTo(object obj)
        {
            // if we are being compared with a null object we are definitely after it
            if (obj == null) return 1;

            // Convert the object reference into an account reference
            IAccount account = obj as IAccount;

            // as generates null if the conversion fails
            if (account == null)
                throw new ArgumentException("Object is not an account");

            // use the balance value as the basis of the comparison
            return this.balance.CompareTo(account.GetBalance());
        }

        public BankAccount(decimal initialBalance)
        {
            balance = initialBalance;
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            // Create 20 accounts with random balances
            List<IAccount> accounts = new List<IAccount>();
            Random rand = new Random(1);
            for(int i=0; i<20; i++)
            {
                IAccount account = new BankAccount(rand.Next(0, 10000));
                accounts.Add(account);
            }

            // Sort the accounts
            accounts.Sort();

            // Display the sorted accounts
            foreach(IAccount account in accounts)
            {
                Console.WriteLine(account.GetBalance());
            }

            Console.ReadKey();
        }
    }
}
```

## Typed IComparable

- Can be used to create a CompareTo that only accepts parameters of a specified type.
- Avoids casting and throwing invalid type exception at runtime

```C#
public interface IAccount: IComparable <IAccount>
{
  void PayInFunds(decimal amount);
  bool WithdrawFunds(decimal amount);
  decimal GetBalance();
}
public class BankAccount: IAccount, IComparable < BankAccount >
{
  private decimal balance;
  public int CompareTo(IAccount account)
  {
    // if we are being compared with a null object we are definitely after it
    if (account == null) return 1;
    // use the balance value as the basis of the comparison
    return this.balance.CompareTo(account.GetBalance());
  }
}
```

## IEnumerable

- The `IEnumerator` interface defines the basic low-level protocol by which elements
  in a collection are traversed—or enumerated—in a forward-only manner. Its declaration
  is as follows:

```C#
public interface IEnumerator
{
  bool MoveNext();
  object Current { get; }
  void Reset();
}
```

- Collections do not usually implement enumerators; instead, they provide enumerators,
  via the interface `IEnumerable`:

```C#
public interface IEnumerable
{
  IEnumerator GetEnumerator();
}
```

- `IEnumerator<int>` interface means it contains a call of
  `GetEnumerator` to get an enumerator from it
- `Enumerable` interface means it can be
  enumerated

```C#
    class EnumeratorThing: IEnumerator<int> , IEnumerable {
      int count;
      int limit;

      public int Current {
        get {
          return count;
        }
      }

      object IEnumerator.Current {
        get {
          return count;
        }
      }

      public EnumeratorThing(int limit) {
        count = 0;
        this.limit = limit;
      }

      public void Dispose() {}

      public bool MoveNext() {
        if (++count == limit)
          return false;
        else
          return true;
      }

      public void Reset() {
        count = 0;
      }

      public IEnumerator GetEnumerator() {
        return this;
      }
    }

    class Program {
      static void Main(string[] args) {
        EnumeratorThing e = new EnumeratorThing(10);

        foreach(int i in e) {
          Console.WriteLine(i);
        }

        Console.ReadKey();
      }
    }
```

## Yield

- To make it easier to create iterators C# includes the `yield` keyword.
- The keyword yield is followed by the return keyword and precedes the value to be
  returned for the current iteration.
  - The C# compiler generates all the `Current` and `MoveNext`
    behaviors that make the iteration work, and also records the state of the iterator method so that
    the iterator method resumes at the statement following the yield statement when the next
    iteration is requested.

Example

```C#
    class EnumeratorThing : IEnumerable<int>
    {
        private int limit;

        public IEnumerator<int> GetEnumerator()
        {
            for (int i = 1; i < 10; i++)
                yield return i;
        }

        IEnumerator IEnumerable.GetEnumerator()
        {
            return GetEnumerator();
        }

        public EnumeratorThing(int limit)
        {
            this.limit = limit;
        }
    }

    class Program
    {
        static void Main(string[] args)
        {
            EnumeratorThing e = new EnumeratorThing(10);

            foreach (int i in e)
            {
                Console.WriteLine(i);
            }

            Console.ReadKey();
        }
    }
```

## IDisposable

```C#
// Summary:
// Provides a mechanism for releasing unmanaged resources.
public interface IDisposable {
  //
  // Summary:
  // Performs applicationdefined
  tasks associated with freeing, releasing, or
  resetting
  // unmanaged resources.
  void Dispose();
}
```

- To trigger, either call `Dispose()` directly or make use of C# `using`

```C#
    class CrucialConnection : IDisposable
   {
       public void Dispose()
       {
           Console.WriteLine("Dispose called");
       }

       public void ThrowException()
       {
           throw new Exception("Bang");
       }

   }
   class Program
   {
       static void Main(string[] args)
       {
           using (CrucialConnection c = new CrucialConnection())
           {
               // do something with the crucial connection
           }

           Console.ReadKey();
       }
   }
```

# Reflection

...

# Events and Callbacks

## Event handlers

- An object can be made to publish events to which other
  objects can subscribe. Components of a solution that communicate using events in this way are
  described as loosely coupled. The only thing one component has to know about the other is the
  design of the publish and subscribe mechanism.

## Action Delegate

- NET libraries provide a number of pre-defined delegate types. One of them is the `Action` delegate
- There are a number of pre-defined Action delegate types. The simplest `Action` delegate
  represents a reference to a method that does not return a result (the method is of type void)
  and doesn’t accept any parameters. You can use an `Action` to create a binding point for
  subscribers

## Event Subscribers

- Subscribers bind to a publisher by using the `+=` operator. The `+=` operator is overloaded to
  apply between a delegate and a behavior
- Delegates added to a published event are called on the same thread as the thread publishing
  the event. If a delegate blocks this thread, the entire publication mechanism is blocked. This
  means that a malicious or badly written subscriber has the ability to block the publication of
  events. This is addressed by the publisher starting an individual task to run each of the event
  subscribers. The Delegate object in a publisher exposes a method called
  `GetInvocationList`, which can be used to get a list of all the subscribers.

Example

```C#
    class Alarm
    {
        // Delegate for the alarm event
        public Action OnAlarmRaised { get; set; }

        // Called to raise an alarm
        public void RaiseAlarm()
        {
            // Only raise the alarm if someone has
            // subscribed.
            OnAlarmRaised?.Invoke();
        }
    }

    class Program
    {
        // Method that must run when the alarm is raised
        static void AlarmListener1()
        {
            Console.WriteLine("Alarm listener 1 called");
        }

        // Method that must run when the alarm is raised
        static void AlarmListener2()
        {
            Console.WriteLine("Alarm listener 2 called");
        }

        static void Main(string[] args)
        {
            // Create a new alarm
            Alarm alarm = new Alarm();

            // Connect the two listener methods
            alarm.OnAlarmRaised += AlarmListener1;
            alarm.OnAlarmRaised += AlarmListener2;

            alarm.RaiseAlarm();
            Console.WriteLine("Alarm raised");
            Console.ReadKey();
        }
    }
```

## Unsubscribing from a delegate

- The `-=` method is used to unsubscribe from events

```C#
    class Alarm
    {
        // Delegate for the alarm event
        public Action OnAlarmRaised { get; set; }

        // Called to raise an alarm
        public void RaiseAlarm()
        {
            // Only raise the alarm if someone has
            // subscribed.
            OnAlarmRaised?.Invoke();
        }
    }

    class Program
    {
        // Method that must run when the alarm is raised
        static void AlarmListener1()
        {
            Console.WriteLine("Alarm listener 1 called");
        }

        // Method that must run when the alarm is raised
        static void AlarmListener2()
        {
            Console.WriteLine("Alarm listener 2 called");
        }

        static void Main(string[] args)
        {
            // Create a new alarm
            Alarm alarm = new Alarm();

            // Connect the two listener methods
            alarm.OnAlarmRaised += AlarmListener1;
            alarm.OnAlarmRaised += AlarmListener2;

            alarm.RaiseAlarm();
            Console.WriteLine("Alarm raised");

            alarm.OnAlarmRaised -= AlarmListener1;

            alarm.RaiseAlarm();
            Console.WriteLine("Alarm raised");

            Console.ReadKey();
        }
    }
```

## Delegates

[Delegates Overview](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/delegates/)

### Func delegate

- The `Func` types provide a range of delegates for methods that accept values and return
  results. There are versions of the Func type that accept up to 16 input items.
- The add method here accepts two integers and returns an integer as the result.

Example

```C#
Func<int,int,int> add = (a, b) => a + b;
```

### Predicate delegate

- The `Predicate` built in delegate type lets you create code that takes a value of a particular
  type and returns true or false.

Example

```C#
Predicate<int> dividesByThree = (i) => i % 3 == 0;
```

....

## **Language Reference**

### **Activator**

[Activator](https://docs.microsoft.com/en-us/dotnet/api/system.activator?view=net-6.0)

#### **Activator.CreateInstance Method**

[Activator.CreateInstance](https://docs.microsoft.com/en-us/dotnet/api/system.activator.createinstance?view=net-6.0)

Example:

```C#
private LkErrorHandler _handler;
...
object[] parameters = { _notificationManagerFacade.Object, _timeMock.Object, _dateTimeCacheMock.Object };
_handler = (T)Activator.CreateInstance(typeof(T), parameters);
```

### **lock statement**

https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock

### **Expression-bodied Members**

[Expression-bodied members](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/statements-expressions-operators/expression-bodied-members)

expression-bodied “fat-arrow” syntax for methods, read-only
properties, operators, and indexers. C# 7 extends this to constructors, read/write
properties, and finalizers.

Example:

```C#
public class Person {
  string name;

  public Person(string name) => Name = name;

  public string Name {
    get => name;
    set => name = value ?? "";
  }

  ~Person() => Console.WriteLine("finalize");
}
```

### **Type-testing operators and cast expression (C# reference)**

[Type-testing operators and cast expression](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast)

#### **[is](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#is-operator)**

```C#
// Check type and then casts it on object ex for further use
if(exception is RequiredFieldMissingException ex) {
}
```

#### **[when](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/when)**

```C#
try {
  _importMapper.MapInsurances(dataObject, patientResult.Insurances.ToList());
} catch (RequiredFieldMissingException exception) when(exception.FieldName == nameof(Insurance.PolicyNumber) ||
  exception.FieldName == nameof(Insurance.GroupNumber)) {
  Logger.Warn($"Failed to map insurance to PE for patient '{patientId}'.", exception);
}
catch (Exception exception) {
  Logger.Error($"Failed to map insurance to PE for patient '{patientId}'.", exception);

  var notificationTitle = "Insurance Import Failed";
  string notificationMessage =
    $ "Error importing patient insurance for patient ({patientId}). " +
    $ "Please contact support.";
  SendErrorNotification(notificationTitle, notificationMessage, exception);

}
```
# **Language Integrated Query (LINQ) (C#)**

[Overview](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/)

## **Standard Query Operators Overview**

[Overview](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/standard-query-operators-overview)

# **Data Structures**

## **List**

### [List.Sort(Comparison<T>)](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1.sort?view=net-7.0)

Sorts the elements in the entire List<T> using the specified `Comparison<T>`.

```C#
public class Example
{
    public static void Main()
    {
        // Create a list of parts.
        List<Part> parts = new List<Part>();

        parts.Sort();

        Console.WriteLine("\nAfter sort by part number:");
        foreach (Part aPart in parts)
        {
            Console.WriteLine(aPart);
        }

        // This shows calling the Sort(Comparison(T) overload using
        // an anonymous method for the Comparison delegate.
        // This method treats null as the lesser of two values.
        parts.Sort(delegate(Part x, Part y)
        {
            if (x.PartName == null && y.PartName == null) return 0;
            else if (x.PartName == null) return -1;
            else if (y.PartName == null) return 1;
            else return x.PartName.CompareTo(y.PartName);
        });

        Console.WriteLine("\nAfter sort by name:");
        foreach (Part aPart in parts)
        {
            Console.WriteLine(aPart);
        }
    }
}
```

## **Use HashSet instead of List**

Instead of:

```C#
var filterNames = documentFilterNames.Trim().Split(',').ToList();
```

Do instead:

```C#
var filterNames = new HashSet<string>(documentFilterNames.Trim().Split(','));
```

`HashSet.Contains` will be O(1) complexity instead of O(n)

# TODO
...........


