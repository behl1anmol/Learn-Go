# Go Interfaces and Polymorphism for C# Developers

## Table of Contents
1. [Interface Basics](#interface-basics)
2. [Interface Declaration Syntax](#interface-declaration-syntax)
3. [Implementing Interfaces (Implicit)](#implementing-interfaces-implicit)
4. [Interface Satisfaction (Structural Typing)](#interface-satisfaction-structural-typing)
5. [Empty Interface (`interface{}`)](#empty-interface)
6. [Type Assertions and Type Switches](#type-assertions-and-type-switches)
7. [Interface Values and Nil Interfaces](#interface-values-and-nil-interfaces)
8. [Interface Composition](#interface-composition)
9. [Interface vs Struct Composition](#interface-vs-struct-composition)
10. [Common Go Interfaces](#common-go-interfaces)
11. [C# Comparison (Explicit vs Implicit)](#c-comparison-explicit-vs-implicit)
12. [Code Examples](#code-examples)
13. [Best Practices](#best-practices)
14. [Common Pitfalls](#common-pitfalls)

---

## Interface Basics

In Go, interfaces are **implicitly implemented** and provide **structural typing** rather than **nominal typing** like in C#.

### Key Differences from C#:
- **Implicit Implementation**: No `:` or `implements` keyword needed
- **Structural Typing**: Method set matches, not explicit declaration
- **No Inheritance**: Interfaces can only embed other interfaces
- **No Access Modifiers**: All interface methods are public

### Method Sets
A type satisfies an interface if it has **all the methods** with the same names, parameter types, and return types.

```go
// C# interface
public interface IPerson {
    void Speak();
}

// Go interface (equivalent)
type Person interface {
    Speak()
}
```

## Interface Declaration Syntax

```go
// Simple interface
interface Name {
    Method1(param Type) ReturnType
    Method2() ReturnType
    Method3(param1 Type1, param2 Type2) (Return1, Return2)
}

// With comments
interface Reader {
    // Read reads up to len(p) bytes into p.
    Read(p []byte) (n int, err error)
}
```

### Key Points:
- Method names start with **uppercase** (exported)
- No parentheses around single return value
- Parenthesis around multiple return values
- No semicolons at end of method declarations

## Implementing Interfaces (Implicit)

```go
// Define the interface
type Speaker interface {
    Speak() string
    Listen(input string) bool
}

// Struct that implements it
type Dog struct {
    name string
}

// No explicit declaration needed!
func (d Dog) Speak() string {
    return d.name + " says woof!"
}

func (d Dog) Listen(input string) bool {
    return input == "treat"
}

// Usage
func main() {
    var s Speaker = Dog{"Buddy"}
    fmt.Println(s.Speak()) // Buddy says woof!
}
```

## Interface Satisfaction (Structural Typing)

```go
// C# requires explicit declaration
public class MyClass : IComparable, IDisposable { ... }

// Go just works if methods match
type MyType struct {}

func (MyType) Compare(other MyType) int { return 0 }
func (MyType) Dispose() { /* cleanup */ }

// Satisfies interface if one exists with those methods
```

## Empty Interface (`interface{}`)

```go
// C#: object (base class of everything)
// Go: interface{} (empty method set)

// Accept any type
func PrintAnything(i interface{}) {
    fmt.Printf("%#v\n", i)
}

// Common usage with reflection
func Describe(i interface{}) {
    fmt.Printf("Type: %T, Value: %v\n", i, i)
}
```

## Type Assertions and Type Switches

```go
// Type assertion
var i interface{} = "hello"
str, ok := i.(string)
// str = "hello", ok = true

num, ok := i.(int)
// num = 0, ok = false

// Type switch
func TypeSwitchExample(i interface{}) {
    switch v := i.(type) {
    case int:
        fmt.Printf("int %d\n", v)
    case string:
        fmt.Printf("string %s\n", v)
    case []int:
        fmt.Printf("[]int %v\n", v)
    default:
        fmt.Printf("unknown type %T\n", v)
    }
}
```

## Interface Values and Nil Interfaces

```go
// Interface value = (value, type)
var w io.Writer
fmt.Println(w == nil) // true

// Interface with nil value but non-nil type
var r *os.File = nil
var rr io.Reader = r
fmt.Println(rr == nil) // false! (value is nil, type is *os.File)

// Always check both value and type
if rr != nil && r == nil {
    // This will panic if you try to use it
}
```

## Interface Composition

```go
// C#: interface inheritance
public interface IAdvanced : IBasic { ... }

// Go: interface embedding (composition)
interface Basic {
    BasicMethod()
}

// Correct: interface embedding
interface Advanced {
    Basic  // Embed Basic interface
    AdvancedMethod()
}
```

## Interface vs Struct Composition

```go
// Struct composition (embedding)
type Base struct {
    name string
}

func (b Base) Hello() {
    fmt.Println("Hello from", b.name)
}

type Derived struct {
    Base  // Embedding
    age int
}

// Derived has Base methods automatically
func main() {
    d := Derived{Base{"example"}, 25}
    d.Hello() // Works! "Hello from example"
}

// Interface composition is just method sets
```

## Common Go Interfaces

### io.Reader
```go
type Reader interface {
    Read(p []byte) (n int, err error)
}
```

### io.Writer
```go
type Writer interface {
    Write(p []byte) (n int, err error)
}
```

### fmt.Stringer
```go
type Stringer interface {
    String() string
}
```

### error
```go
type error interface {
    Error() string
}
```

## C# Comparison (Explicit vs Implicit)

### C# (Explicit)
```csharp
// Must declare implements
public interface IAnimal {
    void Speak();
}

public class Dog : IAnimal {
    public void Speak() {
        Console.WriteLine("Woof!");
    }
}

// Only IAnimal references work
IAnimal animal = new Dog();
```

### Go (Implicit)
```go
// No implements keyword
type IAnimal interface {
    Speak()
}

type Dog struct {}

func (d Dog) Speak() {
    fmt.Println("Woof!")
}

// Any variable with Speak method works
var animal IAnimal = Dog{}
```

## Code Examples

### Example 1: Simple Interface
```go
package main

import "fmt"

type Shape interface {
    Area() float64
    Perimeter() float64
}

type Rectangle struct {
    width, height float64
}

type Circle struct {
    radius float64
}

func (r Rectangle) Area() float64 {
    return r.width * r.height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.width + r.height)
}

func (c Circle) Area() float64 {
    return 3.14159 * c.radius * c.radius
}

func (c Circle) Perimeter() float64 {
    return 2 * 3.14159 * c.radius
}

func PrintShapeInfo(s Shape) {
    fmt.Printf("Area: %.2f, Perimeter: %.2f\n", s.Area(), s.Perimeter())
}

func main() {
    r := Rectangle{5, 3}
    c := Circle{4}

    PrintShapeInfo(r)
    PrintShapeInfo(c)
}
```

### Example 2: Type Switch
```go
package main

import "fmt"

type Vehicle interface {
    Move()
}

type Car struct{ brand string }
func (c Car) Move() { fmt.Println(c.brand, "driving") }

type Plane struct{ model string }
func (p Plane) Move() { fmt.Println(p.model, "flying") }

type Bicycle struct{ brand string }
func (b Bicycle) Move() { fmt.Println(b.brand, "pedaling") }

func HandleVehicle(v Vehicle) {
    switch vehicle := v.(type) {
    case Car:
        fmt.Println("This is a car: ", vehicle.brand)
    case Plane:
        fmt.Println("This is a plane: ", vehicle.model)
    default:
        fmt.Println("Unknown vehicle type")
    }
    v.Move()
}

func main() {
    HandleVehicle(Car{"Tesla"})
    HandleVehicle(Plane{"Boeing 747"})
    HandleVehicle(Bicycle{"Trek"})
}
```

## Best Practices

### 1. Favor Small Interfaces
```go
// Good: Single responsibility
interface Reader {
    Read(p []byte) (n int, err error)
}

// Bad: Large interface
interface FileReader {
    Read(p []byte) (n int, err error)
    Open(filename string) error
    Close() error
    Seek(offset int64, whence int) (int64, error)
}
```

### 2. Return Interfaces, Accept Structs
```go
// Good: Return interface for flexibility
func NewFileReader() io.Reader { ... }

// Good: Accept concrete types when you need specific behavior
func ProcessFile(f *os.File) { ... }
```

### 3. Use Interface Composition
```go
// Compose from smaller interfaces
interface ReadWriteCloser extends Reader, Writer {
    Close() error
}

// Correct Go syntax
interface ReadWriteCloser {
    Reader
    Writer
    Close() error
}
```

### 4. Avoid Interface Pollution
```go
// Don't define interfaces for everything
// Only when you need polymorphism or mocking
```

## Common Pitfalls for C# Developers

### 1. Nil Interface Values
```go
var r io.Reader
// This is nil, but type is nil
// Using it will panic
// r.Read(...) // panic!
```

### 2. Interface vs Nil Receiver
```go
type T struct{}
func (t *T) Method() { ... }

var t *T = nil
var i interface{} = t
// i is not nil! (value is nil, type is *T)
```

### 3. Method Set Rules
```go
// Pointer receivers vs value receivers
// Value method set: only value methods
// Pointer method set: both value and pointer methods

// C# developers: in Go, methods with pointer receivers can only be called on pointers
```

### 4. No Interface Inheritance
```go
// Go doesn't have interface inheritance
// Only embedding (composition)
```

### 5. Exported Methods Only
```go
// All interface methods must be exported (uppercase)
// Unexported methods don't satisfy interfaces
```

### 6. No Generic Constraints (pre-Go 1.18)
```go
// Old way: use interface{} and type assertions
// New way: use type parameters with constraints
```

---

This guide covers the essential differences between Go interfaces and C# interfaces, providing practical examples and best practices for C# developers transitioning to Go. The key takeaway is that Go's interface system is more flexible but requires understanding of structural typing and nil interface behavior.