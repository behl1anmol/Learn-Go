# Go Functions and Methods for C# Developers

This guide covers Go functions and methods with C# comparisons, helping you understand the differences and similarities between the two languages.

## Table of Contents
- [Function Declaration Syntax](#function-declaration-syntax)
- [Parameters](#parameters)
- [Return Values](#return-values)
- [Methods](#methods)
- [Variadic Functions](#variadic-functions)
- [Anonymous Functions and Closures](#anonymous-functions-and-closures)
- [Higher-Order Functions](#higher-order-functions)
- [Defer, Panic, Recover](#defer-panic-recover)
- [Function Types](#function-types)
- [Closures and Variable Capture](#closures-and-variable-capture)
- [Best Practices](#best-practices)

## Function Declaration Syntax

### Go
```go
// Basic function
func add(a int, b int) int {
    return a + b
}

// Shorthand for same type parameters
func add(a, b int) int {
    return a + b
}

// Function without return
func sayHello() {
    fmt.Println("Hello!")
}
```

### C# Comparison
```csharp
// Basic function (method)
int Add(int a, int b) {
    return a + b;
}

// Shorthand not available in C#
int Add(int a, int b) {
    return a + b;
}

// Function without return (void)
void SayHello() {
    Console.WriteLine("Hello!");
}
```

**Key Differences:**
- Go uses `func` keyword instead of type name
- Go doesn't require parentheses around return type
- Go has no `void` keyword - use empty return type

## Parameters

### Go
```go
// Basic parameters
func greet(name string) {
    fmt.Printf("Hello, %s!\n", name)
}

// Multiple parameters
func calculate(a, b int, op string) int {
    switch op {
    case "add":
        return a + b
    case "sub":
        return a - b
    default:
        return 0
    }
}
```

### C# Comparison
```csharp
// Basic parameters
void Greet(string name) {
    Console.WriteLine($"Hello, {name}!\n");
}

// Multiple parameters
int Calculate(int a, int b, string op) {
    switch (op) {
        case "add":
            return a + b;
        case "sub":
            return a - b;
        default:
            return 0;
    }
}
```

**Key Differences:**
- Go doesn't have `in`, `out`, or `ref` keywords
- Go passes all arguments by value by default
- For reference types, Go passes a copy of the reference (similar to C#)

## Return Values

### Go
```go
// Single return value
func square(x int) int {
    return x * x
}

// Multiple return values
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

// Named return values
func calculateRect(width, height float64) (area, perimeter float64) {
    area = width * height
    perimeter = 2 * (width + height)
    return // naked return
}
```

### C# Comparison
```csharp
// Single return value
int Square(int x) {
    return x * x;
}

// Multiple return values (using tuples)
(int, string) Divide(int a, int b) {
    if (b == 0) {
        return (0, "division by zero");
    }
    return (a / b, null);
}

// Named return values (not directly supported)
(int Area, int Perimeter) CalculateRect(int width, int height) {
    return (width * height, 2 * (width + height));
}
```

**Key Differences:**
- Go natively supports multiple return values
- Go allows named return values for cleaner code
- Go's error handling is built into return values

## Methods

### Go
```go
// Struct definition
type Rectangle struct {
    width  float64
    height float64
}

// Method with value receiver
func (r Rectangle) Area() float64 {
    return r.width * r.height
}

// Method with pointer receiver
func (r *Rectangle) Scale(factor float64) {
    r.width *= factor
    r.height *= factor
}

// Usage
rect := Rectangle{width: 10, height: 5}
area := rect.Area()        // Value receiver - copy made
rect.Scale(2)              // Pointer receiver - modifies original
```

### C# Comparison
```csharp
// Class definition
class Rectangle {
    public float Width { get; set; }
    public float Height { get; set; }

    // Method (always works on instance)
    public float Area() {
        return Width * Height;
    }

    // Method that modifies instance
    public void Scale(float factor) {
        Width *= factor;
        Height *= factor;
    }
}

// Usage
var rect = new Rectangle { Width = 10, Height = 5 };
float area = rect.Area();
rect.Scale(2);
```

**Key Differences:**
- Go uses explicit receiver syntax `(r Type)`
- Go distinguishes between value and pointer receivers
- Go doesn't have `this` keyword - uses receiver name

## Variadic Functions

### Go
```go
// Variadic function
func sum(nums ...int) int {
    total := 0
    for _, num := range nums {
        total += num
    }
    return total
}

// Usage
result := sum(1, 2, 3, 4, 5) // 15
numbers := []int{1, 2, 3, 4, 5}
result2 := sum(numbers...) // Spread operator
```

### C# Comparison
```csharp
// Params keyword (similar to variadic)
int Sum(params int[] nums) {
    int total = 0;
    foreach (int num in nums) {
        total += num;
    }
    return total;
}

// Usage
int result = Sum(1, 2, 3, 4, 5);
int[] numbers = { 1, 2, 3, 4, 5 };
int result2 = Sum(numbers);
```

**Key Differences:**
- Go uses `...Type` syntax
- Go requires explicit spread operator `...` when passing slices
- Go's variadic parameters must be the last parameter

## Anonymous Functions and Closures

### Go
```go
// Anonymous function
func main() {
    // Immediately invoked anonymous function
    func() {
        fmt.Println("Hello from anonymous function!")
    }()

    // Function assigned to variable
    greeting := func(name string) {
        fmt.Printf("Hello, %s!\n", name)
    }
    greeting("Alice")

    // Closure
    x := 10
    addX := func(y int) int {
        return x + y // captures x from surrounding scope
    }
    fmt.Println(addX(5)) // 15
}
```

### C# Comparison
```csharp
// Anonymous function (lambda)
void Main() {
    // Immediately invoked lambda
    new Action(() => {
        Console.WriteLine("Hello from anonymous function!");
    })();

    // Function assigned to variable
    Action<string> greeting = (name) => {
        Console.WriteLine($"Hello, {name}!");
    };
    greeting("Alice");

    // Closure
    int x = 10;
    Func<int, int> addX = (y) => x + y; // captures x
    Console.WriteLine(addX(5)); // 15
}
```

**Key Differences:**
- Go uses `func() { ... }()` syntax for IIFE
- Go closures capture variables by reference
- Go doesn't have lambda expression syntax (uses anonymous functions)

## Higher-Order Functions

### Go
```go
// Function that takes a function as parameter
func applyOperation(a, b int, op func(int, int) int) int {
    return op(a, b)
}

// Function that returns a function
func makeAdder(x int) func(int) int {
    return func(y int) int {
        return x + y
    }
}

// Usage
add := func(a, b int) int { return a + b }
result := applyOperation(5, 3, add) // 8

add5 := makeAdder(5)
fmt.Println(add5(3)) // 8
fmt.Println(add5(10)) // 15
```

### C# Comparison
```csharp
// Function that takes a function as parameter
int ApplyOperation(int a, int b, Func<int, int, int> op) {
    return op(a, b);
}

// Function that returns a function
Func<int, int> MakeAdder(int x) {
    return (y) => x + y;
}

// Usage
Func<int, int, int> add = (a, b) => a + b;
int result = ApplyOperation(5, 3, add);

Func<int, int> add5 = MakeAdder(5);
Console.WriteLine(add5(3)); // 8
Console.WriteLine(add5(10)); // 15
```

**Key Differences:**
- Go uses `func` keyword for function types
- Go's function types are more explicit
- Go doesn't have built-in delegate types like C#

## Defer, Panic, Recover

### Go
```go
// Defer
func readFile(filename string) error {
    file, err := os.Open(filename)
    if err != nil {
        return err
    }
    defer file.Close() // Guaranteed to run on function exit

    // Read file...
    return nil
}

// Panic and Recover
func riskyOperation() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Printf("Recovered from panic: %v\n", r)
        }
    }()

    // This will panic
    panic("something went wrong")

    fmt.Println("This won't execute")
}

// Usage
riskyOperation()
```

### C# Comparison
```csharp
// Using statement (similar to defer)
string ReadFile(string filename) {
    using (var file = new StreamReader(filename)) {
        return file.ReadToEnd();
    }
}

// Try-catch (similar to panic/recover)
void RiskyOperation() {
    try {
        throw new Exception("something went wrong");
    } catch (Exception ex) {
        Console.WriteLine($"Caught exception: {ex.Message}");
    }
}

// Usage
RiskyOperation();
```

**Key Differences:**
- Go's `defer` is more flexible than C#'s `using`
- Go's `panic` is similar to exceptions but used differently
- Go's `recover` only works in deferred functions
- Go encourages error returns over panic

## Function Types

### Go
```go
// Function type definition
type Calculator func(int, int) int

// Functions implementing the type
func add(a, b int) int { return a + b }
func sub(a, b int) int { return a - b }

// Function that takes Calculator type
func operate(a, b int, calc Calculator) int {
    return calc(a, b)
}

// Usage
result := operate(10, 5, add) // 15
result2 := operate(10, 5, sub) // 5
```

### C# Comparison
```csharp
// Delegates (similar to function types)
delegate int Calculator(int a, int b);

// Methods implementing the delegate
int Add(int a, int b) => a + b;
int Sub(int a, int b) => a - b;

// Function that takes delegate
int Operate(int a, int b, Calculator calc) {
    return calc(a, b);
}

// Usage
int result = Operate(10, 5, Add); // 15
int result2 = Operate(10, 5, Sub); // 5
```

**Key Differences:**
- Go uses type aliases for function types
- Go's function types are more explicit and type-safe
- Go doesn't have built-in delegate types

## Closures and Variable Capture

### Go
```go
// Closure capturing variables
func makeCounter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}

// Usage
counter := makeCounter()
fmt.Println(counter()) // 1
fmt.Println(counter()) // 2
fmt.Println(counter()) // 3

// Closure with multiple variables
func makeAdderPair() (func(int) int, func(int) int) {
    x := 0
    addX := func(y int) int {
        x += y
        return x
    }
    getX := func() int {
        return x
    }
    return addX, getX
}

add, get := makeAdderPair()
fmt.Println(add(5))  // 5
fmt.Println(add(3))  // 8
fmt.Println(get())   // 8
```

### C# Comparison
```csharp
// Closure capturing variables
Func<int> makeCounter = () => {
    int count = 0;
    return () => {
        count++;
        return count;
    };
}();

// Usage
Console.WriteLine(makeCounter()); // 1
Console.WriteLine(makeCounter()); // 2
Console.WriteLine(makeCounter()); // 3

// Closure with multiple variables
(Func<int, int>, Func<int>) makeAdderPair = () => {
    int x = 0;
    Func<int, int> addX = (y) => {
        x += y;
        return x;
    };
    Func<int> getX = () => x;
    return (addX, getX);
}();

var (add, get) = makeAdderPair;
Console.WriteLine(add(5));  // 5
Console.WriteLine(add(3));  // 8
Console.WriteLine(get());   // 8
```

**Key Differences:**
- Go closures capture variables by reference
- Go doesn't have expression-bodied syntax for closures
- Go's closure syntax is more verbose but explicit

## Best Practices for Function Design

### 1. Keep Functions Small and Focused
```go
// Bad: Does too many things
func processOrder(order Order) error {
    validateOrder(order)
    calculateTotal(order)
    applyDiscount(order)
    saveToDatabase(order)
    sendConfirmationEmail(order)
    return nil
}

// Good: Single responsibility
func processOrder(order Order) error {
    if err := validateOrder(order); err != nil {
        return err
    }
    if err := calculateTotal(order); err != nil {
        return err
    }
    if err := applyDiscount(order); err != nil {
        return err
    }
    if err := saveToDatabase(order); err != nil {
        return err
    }
    return sendConfirmationEmail(order)
}
```

### 2. Use Named Return Values for Clarity
```go
// Good: Named return values
func divide(a, b float64) (result float64, err error) {
    if b == 0 {
        err = errors.New("division by zero")
        return
    }
    result = a / b
    return
}
```

### 3. Handle Errors Properly
```go
// Bad: Ignoring errors
func readFile(filename string) string {
    data, _ := ioutil.ReadFile(filename) // Don't do this!
    return string(data)
}

// Good: Proper error handling
func readFile(filename string) (string, error) {
    data, err := ioutil.ReadFile(filename)
    if err != nil {
        return "", err
    }
    return string(data), nil
}
```

### 4. Use Pointer Receivers Wisely
```go
// Use pointer receiver when:
// - Method modifies the receiver
// - Receiver is large (avoid copying)
// - Consistency with other methods

type User struct {
    ID       int
    Name     string
    Password string
}

// Good: Pointer receiver for modification
func (u *User) UpdatePassword(newPassword string) {
    u.Password = newPassword
}

// Good: Value receiver for read-only
func (u User) DisplayName() string {
    return fmt.Sprintf("%s (#%d)", u.Name, u.ID)
}
```

### 5. Document Your Functions
```go
// Good: Clear documentation
// CalculateArea returns the area of a rectangle.
// It returns an error if width or height is negative.
func CalculateArea(width, height float64) (float64, error) {
    if width < 0 || height < 0 {
        return 0, errors.New("dimensions cannot be negative")
    }
    return width * height, nil
}
```

## C# to Go Function Translation Cheat Sheet

| C# Feature | Go Equivalent | Notes |
|------------|---------------|-------|
| `void` return | No return type | Go functions always return something |
| `out` parameters | Multiple return values | More idiomatic in Go |
| `ref` parameters | Pointer receivers or slices | Go passes by value by default |
| `params` keyword | `...` variadic | Similar functionality |
| Lambdas | Anonymous functions | Slightly different syntax |
| Delegates | Function types | More explicit in Go |
| Exceptions | Error returns + panic/recover | Error handling is explicit |
| `using` statement | `defer` | Different scope and usage |

## Conclusion

Go's function system offers powerful features like multiple return values, first-class functions, and explicit error handling that differ from C#'s approach. While C# provides more syntactic sugar and built-in features like delegates and LINQ, Go's simplicity and explicitness often lead to more maintainable code.

Key takeaways for C# developers:
- Embrace Go's error handling pattern instead of exceptions
- Use multiple return values instead of `out` parameters
- Understand when to use value vs pointer receivers
- Leverage closures and higher-order functions
- Keep functions small and focused on a single responsibility

With practice, you'll find Go's function system to be both powerful and elegant, offering a different but equally capable approach to solving programming problems.