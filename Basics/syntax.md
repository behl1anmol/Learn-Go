# Go Syntax Basics

This document covers the fundamental syntax of the Go programming language, highlighting key differences and similarities with C# for developers transitioning from the .NET ecosystem.

## Program Structure

Every Go program starts with a package declaration and consists of functions, variables, and statements.

### Basic Program Structure

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

**Key Points:**
- Every Go file must begin with `package` declaration
- `main` package indicates an executable program
- `main` function is the entry point
- `import` statement brings in packages (similar to `using` in C#)
- Statements don't require semicolons (they're inserted automatically)
- Curly braces define code blocks (similar to C#)

## Keywords

Go has 25 reserved keywords that cannot be used as identifiers:

```
break    default      func     interface  select
case     defer        go       map        struct
chan     else         goto     package    switch
const    fallthrough  if       range      type
continue for          import   return     var
```

**Comparison with C#:** Many keywords are similar (if, else, for, return, var, const, struct, interface, switch, case, break, continue) but Go has unique ones like `defer`, `go`, `chan`, `select` related to its concurrency model.

## Comments

```go
// Single line comment

/*
Multi-line comment
*/
```

## Identifiers

Identifiers in Go:
- Must start with a letter or underscore
- Can contain letters, digits, and underscores
- Are case-sensitive
- Exported (public) identifiers start with uppercase letter
- Unexported (private) identifiers start with lowercase letter

**Comparison with C#:** Similar rules, but Go uses case for visibility rather than `public`/`private` keywords.

## Basic Syntax Elements

### Statements and Blocks

```go
// Simple statement
x := 10

// Block
{
    y := 20
    fmt.Println(y)
}

// Control flow block
if x > 5 {
    fmt.Println("x is greater than 5")
}
```

**Note:** Unlike C#, Go doesn't require semicolons at the end of statements (though you can use them).

### Declarations

There are four major kinds of declarations:
1. `const` - for constants
2. `var` - for variables
3. `type` - for defining new types
4. `func` - for declaring functions

## Examples

### 1. Package and Import Examples

```go
// Package declaration
package main

// Single import
import "fmt"

// Multiple imports
import (
    "fmt"
    "math"
    "strings"
)

// Alternative syntax for multiple imports
import (
    "database/sql"
    "net/http"
)

// Aliased imports
import (
    f "fmt"  // f is now an alias for fmt
    m "math"
)
```

### 2. Function Declaration Examples

```go
// Simple function with no return value
func sayHello() {
    fmt.Println("Hello!")
}

// Function with parameters
func greet(name string) {
    fmt.Printf("Hello, %s!\n", name)
}

// Function with return value
func add(a, b int) int {
    return a + b
}

// Function with multiple return values
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}

// Function with named return values
func calculate(x, y int) (sum, product int) {
    sum = x + y
    product = x * y
    return // named return values
}
```

### 3. Variable Declaration Examples

```go
// Variable declaration with type
var age int = 25

// Variable declaration with type (zero value)
var count int

// Variable declaration with initialization
var name = "John"

// Multiple variables of same type
var x, y, z = 1, 2, 3

// Different types
var (
    a int     = 10
    b float64 = 3.14
    c string  = "Go"
)

// Short variable declaration (inside functions only)
temperature := 98.6
isTrue := true
message := "Hello, Go!"

// Multiple short declarations
x, y := 1, 2
x, y = y, x // swap values
```

### 4. Constant Declaration Examples

```go
// Simple constant
const Pi = 3.14159

// Typed constant
const MaxInt int = 2147483647

// Multiple constants
const (
    Monday = 1
    Tuesday = 2
    Wednesday = 3
)

// Block of constants
const (
    size int64 = 1024
    eof       = -1
    name      = "Go"
)

// iota enumeration
const (
    A = iota // 0
    B = iota // 1
    C = iota // 2
)

// Or more compact with implicit iota
const (
    D = iota // 0
    E        // 1
    F        // 2
)
```

### 5. Control Flow Examples

```go
// If statement
if age >= 18 {
    fmt.Println("You are an adult")
} else {
    fmt.Println("You are a minor")
}

// If with initialization
if score := 95; score >= 90 {
    fmt.Println("Grade: A")
} else if score >= 80 {
    fmt.Println("Grade: B")
} else {
    fmt.Println("Grade: C")
}

// For loop (only loop type in Go)
for i := 0; i < 5; i++ {
    fmt.Println(i)
}

// Infinite loop
for {
    fmt.Println("This will run forever")
    break // exit condition
}

// For-each style loop
numbers := []int{1, 2, 3, 4, 5}
for index, value := range numbers {
    fmt.Printf("Index: %d, Value: %d\n", index, value)
}

// While loop style
sum := 0
for i := 0; i <= 10; i++ {
    sum += i
}

// Switch statement (no fallthrough by default)
grade := 'B'
switch grade {
case 'A':
    fmt.Println("Excellent")
case 'B':
    fmt.Println("Good")
case 'C':
    fmt.Println("Average")
default:
    fmt.Println("Needs improvement")
}

// Switch with multiple cases
switch day := "Monday"; day {
case "Monday", "Tuesday", "Wednesday", "Thursday", "Friday":
    fmt.Println("Weekday")
case "Saturday", "Sunday":
    fmt.Println("Weekend")
}

// Switch without expression (if-else alternative)
switch {
case hour < 12:
    fmt.Println("Good morning")
case hour < 18:
    fmt.Println("Good afternoon")
default:
    fmt.Println("Good evening")
}
```

### 6. Array and Slice Examples

```go
// Array (fixed size)
var numbers [5]int // array of 5 integers
numbers[0] = 1
numbers[1] = 2

// Array initialization
primes := [5]int{2, 3, 5, 7, 11}

// Array literal with inferred size
names := [...]string{"Alice", "Bob", "Charlie"}

// Slice (dynamic array)
var scores []int
scores = append(scores, 85, 90, 78)

// Slice literal
fruits := []string{"apple", "banana", "orange"}

// Slice with make
numbers := make([]int, 5) // slice of length 5, capacity 5

// Slice with length and capacity
buffer := make([]byte, 0, 1024) // length 0, capacity 1024

// Slice from array
arr := [5]int{1, 2, 3, 4, 5}
slice := arr[1:4] // elements 2, 3, 4

// Iterate over slice
for i, v := range slice {
    fmt.Printf("Index: %d, Value: %d\n", i, v)
}
```

### 7. Map Examples

```go
// Map declaration
var ages map[string]int

// Map with make
ages = make(map[string]int)

// Map initialization
ages = map[string]int{
    "Alice": 25,
    "Bob":   30,
    "Carol": 35,
}

// Add/update values
ages["David"] = 28

// Get value
age := ages["Alice"]

// Check if key exists
if age, ok := ages["Bob"]; ok {
    fmt.Printf("Bob is %d years old\n", age)
}

// Delete key
delete(ages, "Carol")

// Iterate over map
for name, age := range ages {
    fmt.Printf("%s is %d years old\n", name, age)
}
```

### 8. Struct Examples

```go
// Struct definition
type Person struct {
    Name string
    Age  int
    City string
}

// Create struct
var p1 Person
p1.Name = "Alice"
p1.Age = 25
p1.City = "New York"

// Struct literal
p2 := Person{
    Name: "Bob",
    Age:  30,
    City: "Los Angeles",
}

// Struct with field order
p3 := Person{"Charlie", 35, "Chicago"}

// Access struct fields
fmt.Printf("%s is %d years old\n", p1.Name, p1.Age)

// Nested structs
type Address struct {
    Street string
    City   string
    Zip    string
}

type Employee struct {
    Person     // Anonymous field (embedding)
    Department string
    Address    Address
}

e := Employee{
    Person: Person{Name: "Alice", Age: 30},
    Department: "Engineering",
    Address: Address{
        Street: "123 Main St",
        City:   "New York",
        Zip:    "10001",
    },
}

fmt.Printf("%s works in %s\n", e.Name, e.Department)
fmt.Printf("Address: %s, %s %s\n", e.Address.Street, e.Address.City, e.Address.Zip)
```

### 9. Pointer Examples

```go
// Basic pointer
var x int = 42
var p *int = &x  // p points to x

fmt.Println(*p)  // dereference pointer - prints 42

// Pointer to struct
type Point struct {
    X, Y int
}

p1 := Point{10, 20}
ptr := &p1
fmt.Printf("(%d, %d)\n", ptr.X, ptr.Y) // (*p1).X and (*p1).Y are also valid

// Pointer parameters
func increment(x *int) {
    *x++
}

value := 10
increment(&value)
fmt.Println(value) // prints 11

// Pointer receiver methods
type Rectangle struct {
    Width, Height int
}

func (r *Rectangle) Area() int {
    return r.Width * r.Height
}

rect := Rectangle{Width: 10, Height: 20}
fmt.Println(rect.Area()) // prints 200
```

### 10. Error Handling Examples

```go
// Function that returns error
func divideNumbers(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("cannot divide by zero")
    }
    return a / b, nil
}

// Using the function
result, err := divideNumbers(10, 0)
if err != nil {
    fmt.Println("Error:", err)
} else {
    fmt.Println("Result:", result)
}

// Custom error type
type MyError struct {
    Code    int
    Message string
}

func (e *MyError) Error() string {
    return fmt.Sprintf("Error %d: %s", e.Code, e.Message)
}

func doSomething() error {
    return &MyError{Code: 404, Message: "Resource not found"}
}

if err := doSomething(); err != nil {
    fmt.Println("Custom error:", err)
}
```

## Next Steps

Now that you understand the basic syntax structure, proceed to:
1. [Data Types](types.md) - Learn about Go's type system
2. [Variables & Constants](variables.md) - Understand how to declare and use variables