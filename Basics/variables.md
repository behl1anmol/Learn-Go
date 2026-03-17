# Go Variables and Constants

This document covers how to declare and use variables and constants in Go, with comparisons to C# for developers transitioning from .NET.

## Variable Declarations

Go has three ways to declare variables:

### 1. `var` Declaration (Explicit Type)

```go
// Basic declaration
var x int
var name string
var isActive bool

// Declaration with initialization
var age int = 25
var height float64 = 5.8
var isStudent bool = true

// Multiple variables
var a, b int
var x, y, z = 1, 2, 3

// Grouped declarations
var (
    firstName string = "Alice"
    lastName  string = "Smith"
    age       int    = 30
    isMarried bool   = false
)
```

**C# Comparison:** Similar to C#'s explicit variable declarations but without the need for `new` keyword.

### 2. Short Declaration (`:=`)

```go
// Inside functions only
name := "Bob"
age := 25
isStudent := true

// Multiple declarations
x, y, z := 1, 2, 3

// Type inference
count := 10          // int
price := 19.99       // float64
temperature := 98.6  // float64
message := "Hello"   // string
```

**Important:** Short declaration (`:=`) can only be used inside functions, not at package level.

**C# Comparison:** Similar to C#'s `var` keyword but with `:=` syntax and more restrictive usage.

### 3. `new` Declaration

```go
// Allocate zero value and return pointer
p := new(int)     // *int, value is 0
name := new(string) // *string, value is ""
```

**C# Comparison:** Similar to `new` in C# but returns a pointer to the zero value.

## Variable Scope

Go has block-level scope:

```go
package main

import "fmt"

var globalVar = "I'm global" // Package-level scope

func main() {
    localVar := "I'm local" // Function-level scope

    if true {
        blockVar := "I'm block-scoped" // Block-level scope
        fmt.Println(localVar)   // OK: visible here
        fmt.Println(globalVar)  // OK: global is always visible
    }

    // fmt.Println(blockVar) // ERROR: not visible here
}
```

**Key Points:**
- Package-level variables are visible throughout the package
- Function parameters and return values are function-scoped
- Block-scoped variables are only visible within their block
- No hoisting like JavaScript - variables are only visible after declaration

**C# Comparison:** Similar to C#'s block scoping but Go doesn't have class-level instance variables in the same way (use struct fields instead).

## Variable Shadowing

Go allows variable shadowing (redeclaring a variable in an inner scope):

```go
func main() {
    x := 10

    if true {
        x := 20 // shadows outer x
        fmt.Println(x) // prints 20
    }

    fmt.Println(x) // prints 10 (outer x unchanged)
}
```

**C# Comparison:** C# also allows shadowing but Go's is more explicit and common in practice.

## Constants

Constants are declared with `const` and must be assignable at compile time:

```go
// Basic constants
const Pi = 3.14159
const MaxRetries = 5
const APIKey = "abc123"

// Typed constants
const MaxInt int = 2147483647
const DefaultTimeout time.Duration = 30 * time.Second

// Multiple constants
const (
    Monday = 1
    Tuesday = 2
    Wednesday = 3
    Thursday = 4
    Friday = 5
    Saturday = 6
    Sunday = 7
)

// Using iota for enumerations
const (
    StatusOK = iota     // 0
    StatusWarning       // 1
    StatusError         // 2
)

// Bit flags with iota
const (
    FlagRead  = 1 << iota // 1 << 0 = 1
    FlagWrite             // 1 << 1 = 2
    FlagExecute           // 1 << 2 = 4
)

// Untyped constants (more flexible)
const (
    Answer = 42          // untyped int
    PiVal = 3.14159      // untyped float
    Name = "Go"          // untyped string
)
```

**C# Comparison:** Similar to C#'s `const` but Go's constants are more flexible (can be untyped).

## Zero Values

Every variable has a zero value if not explicitly initialized:

```go
var i int       // 0
var f float64   // 0.0
var b bool      // false
var s string    // "" (empty string)
var p *int      // nil
var a []int     // nil
var m map[string]int // nil

// For structs
var p Person    // Person with all fields zero-valued
```

**C# Comparison:** C# structs have default constructors; Go structs automatically zero-initialize.

## Variable Assignment

```go
// Simple assignment
x = 10
name = "Alice"

// Multiple assignment
x, y = 1, 2

// Swap values (idiomatic Go)
x, y = y, x

// Short declaration with assignment
count := 0
count = 1 // re-assignment allowed
```

## Pointer Variables

```go
// Pointer declaration
var p *int

// Pointer to existing variable
var x int = 42
p = &x // p now points to x

// Dereference
fmt.Println(*p) // prints 42
*p = 100       // changes x to 100

// Pointer to new variable
p = new(int)   // allocates int, initializes to 0
*p = 42
```

**C# Comparison:** Similar to C#'s pointers but Go's are safer and more restricted.

## Function Parameters and Return Values

```go
// Parameters are passed by value (copy)
func increment(x int) {
    x++ // modifies copy, not original
}

// To modify original, use pointer
func incrementPtr(x *int) {
    *x++ // modifies original
}

// Return values
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}

// Named return values
func calculate(x, y int) (sum, product int) {
    sum = x + y
    product = x * y
    return // returns sum and product
}
```

**C# Comparison:** C# passes value types by value, reference types by reference; Go always passes by value but you can pass pointers for reference semantics.

## Best Practices

### Variable Naming

```go
// Good naming conventions
goodName := "Alice"     // camelCase for variables
maxRetries := 5        // descriptive names
userID := 123          // clear abbreviations

// Bad naming (avoid)
x := "Bob"            // too vague
n := 42                // meaningless
flag := true          // unclear purpose
```

### Variable Declaration Style

```go
// Prefer short declaration in functions
func process() {
    count := 0
    name := "Alice"

    // Use var for zero values or explicit types
    var buffer []byte
    var timeout time.Duration
}

// Group related declarations
var (
    serverURL  = "https://api.example.com"
    timeout    = 30 * time.Second
    maxRetries = 3
)
```

### Constants vs Variables

```go
// Use const for unchanging values
const MaxUsers = 100
const DefaultTimeout = 30 * time.Second

// Use var for values that might change
var currentUsers = 0
var config = loadConfig()
```

## Common Pitfalls

### 1. Unused Variables

```go
func main() {
    x := 10
    y := 20
    // ERROR: x declared but not used
    fmt.Println(y)
}
```

**Solution:** Use blank identifier `_` for unused variables:

```go
_, err := someFunction() // ignore first return value
```

### 2. Short Declaration in Package Scope

```go
// ERROR: := only allowed inside functions
package main

var := 10 // compile error
```

### 3. Shadowing Confusion

```go
func main() {
    x := 10
    if true {
        x := 20 // shadows outer x
        fmt.Println(x) // 20
    }
    fmt.Println(x) // 10 - might be confusing
}
```

## Exercises

1. Declare variables of each basic type using both `var` and `:=`
2. Create a struct type and declare a variable of that type
3. Write a function that takes a pointer parameter and modifies the value
4. Create constants using `iota` for an enumeration
5. Declare a map and add some key-value pairs

Next, move on to [Keywords & Control Flow](keywords-controlflow.md) for deep dive on decision structures.