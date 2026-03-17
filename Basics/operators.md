# Go Operators and Expressions

This guide covers Go operators and expressions with a focus on differences from C# for C# developers transitioning to Go.

## Table of Contents
1. [Arithmetic Operators](#arithmetic-operators)
2. [Comparison Operators](#comparison-operators)
3. [Logical Operators](#logical-operators)
4. [Bitwise Operators](#bitwise-operators)
5. [Assignment Operators](#assignment-operators)
6. [Address Operators](#address-operators)
7. [Operator Precedence](#operator-precedence)
8. [Expression Evaluation](#expression-evaluation)
9. [C# Comparison Summary](#c-comparison-summary)
10. [Common Pitfalls](#common-pitfalls)
11. [Best Practices](#best-practices)

## Arithmetic Operators

| Operator | Description | C# Equivalent | Go Notes |
|----------|-------------|---------------|----------|
| `+` | Addition / String concatenation | `+` | For strings, uses `+` (not `+`)
| `-` | Subtraction | `-` | Same as C#
| `*` | Multiplication | `*` | Same as C#
| `/` | Division | `/` | Integer division truncates, same as C#
| `%` | Modulus | `%` | Same as C#, but only for integers
| `++` | Increment (postfix) | `++` | Only postfix: `x++`, not `++x`
| `--` | Decrement (postfix) | `--` | Only postfix: `x--`, not `--x`
`
### Examples
```go
package main

import "fmt"

func main() {
    // Basic arithmetic
    a := 10 + 5   // 15
    b := 10 - 5   // 5
    c := 10 * 5   // 50
    d := 10 / 5   // 2
    e := 10 % 3   // 1

    // Increment/decrement
    x := 5
    x++          // x is now 6 (postfix only)
    x--          // x is now 5

    // String concatenation
    s1 := "Hello, "
    s2 := "World!"
    s3 := s1 + s2  // "Hello, World!"

    fmt.Printf("Results: %d, %d, %d, %d, %d, %d, %s\n", a, b, c, d, e, x, s3)
}
```

**Key Difference**: Go only supports postfix increment/decrement (`x++`, `x--`), not prefix (`++x`, `--x`).

## Comparison Operators

| Operator | Description | C# Equivalent | Go Notes |
|----------|-------------|---------------|----------|
| `==` | Equal to | `==` | Same as C#
| `!=` | Not equal to | `!=` | Same as C#
| `<` | Less than | `<` | Same as C#
| `<=` | Less than or equal | `<=` | Same as C#
| `>` | Greater than | `>` | Same as C#
| `>=` | Greater than or equal | `>=` | Same as C#

### Examples
```go
package main

import "fmt"

func main() {
    a := 5
    b := 10

    fmt.Println(a == b)  // false
    fmt.Println(a != b)  // true
    fmt.Println(a < b)   // true
    fmt.Println(a <= b)  // true
    fmt.Println(a > b)   // false
    fmt.Println(a >= b)  // false

    // String comparison
    s1 := "apple"
    s2 := "banana"
    fmt.Println(s1 < s2)  // true (lexicographic comparison)
}
```

**Key Difference**: String comparison in Go uses lexicographic ordering based on Unicode code points.

## Logical Operators

| Operator | Description | C# Equivalent | Go Notes |
|----------|-------------|---------------|----------|
| `&&` | Logical AND | `&&` | Same as C#
| `||` | Logical OR | `||` | Same as C#
| `!` | Logical NOT | `!` | Same as C#

### Examples
```go
package main

import "fmt"

func main() {
    a := true
    b := false

    fmt.Println(a && b)  // false
    fmt.Println(a || b)  // true
    fmt.Println(!a)      // false

    // Short-circuiting example
    x := 5
    y := 0

    // Safe: y != 0 prevents division by zero
    if y != 0 && x/y > 1 {
        fmt.Println("This won't execute")
    }

    // Unsafe: would cause division by zero
    if x/y > 1 && y != 0 {
        fmt.Println("This would crash")
    }
}
```

**Key Difference**: Go has strict short-circuiting like C#, but the evaluation order matters for side effects.

## Bitwise Operators

| Operator | Description | C# Equivalent | Go Notes |
|----------|-------------|---------------|----------|
| `&` | Bitwise AND | `&` | Same as C#
| `|` | Bitwise OR | `|` | Same as C#
| `^` | Bitwise XOR | `^` | Same as C#
| `<<` | Left shift | `<<` | Same as C#
| `>>` | Right shift | `>>` | Same as C#, but no arithmetic vs logical distinction
| `&^` | Bit clear (AND NOT) | No direct equivalent | Unique to Go

### Examples
```go
package main

import "fmt"

func main() {
    a := 0b1010  // 10 in binary
    b := 0b1100  // 12 in binary

    fmt.Printf("%b AND %b = %b\n", a, b, a & b)    // 1010 AND 1100 = 1000
    fmt.Printf("%b OR %b = %b\n", a, b, a | b)     // 1010 OR 1100 = 1110
    fmt.Printf("%b XOR %b = %b\n", a, b, a ^ b)    // 1010 XOR 1100 = 0110
    fmt.Printf("%b << 2 = %b\n", a, a << 2)       // 1010 << 2 = 101000
    fmt.Printf("%b >> 1 = %b\n", a, a >> 1)       // 1010 >> 1 = 101
    fmt.Printf("%b &^ %b = %b\n", a, b, a &^ b)    // 1010 &^ 1100 = 0010

    // Bit clear example: clear bits set in b from a
    fmt.Printf("Clear bits: %b\n", a &^ b)
}
```

**Key Difference**: Go's `&^` (bit clear) operator is unique and very useful for clearing specific bits.

## Assignment Operators

| Operator | Description | C# Equivalent | Go Notes |
|----------|-------------|---------------|----------|
| `=` | Simple assignment | `=` | Same as C#
| `+=` | Add and assign | `+=` | Same as C#
| `-=` | Subtract and assign | `-=` | Same as C#
| `*=` | Multiply and assign | `*=` | Same as C#
| `/=` | Divide and assign | `/=` | Same as C#
| `%=` | Modulus and assign | `%=` | Same as C#
| `&=`, `|=`, `^=`, `<<=`, `>>=`, `&^=` | Bitwise and assign | Similar in C# | Same as C#

### Examples
```go
package main

import "fmt"

func main() {
    a := 10

    // Basic assignment
    b := a

    // Compound assignments
    a += 5   // a = 15
    a -= 3   // a = 12
    a *= 2   // a = 24
    a /= 4   // a = 6
    a %= 4   // a = 2

    // Bitwise compound assignments
    c := 0b1010
    c &= 0b1100  // c = 0b1000
    c |= 0b0011  // c = 0b1011
    c ^= 0b0101  // c = 0b1110
    c <<= 1      // c = 0b11100
    c >>= 2      // c = 0b111

    fmt.Printf("Final values: %d, %d, %b\n", a, b, c)
}
```

## Address Operators

| Operator | Description | C# Equivalent | Go Notes |
|----------|-------------|---------------|----------|
| `&` | Address of | `ref` (in some contexts) | Gets memory address
| `*` | Dereference | `*` (pointer) | Access value at address

### Examples
```go
package main

import "fmt"

func main() {
    a := 42

    // Get address
    var ptr *int = &a
    fmt.Printf("Address of a: %p\n", ptr)
    fmt.Printf("Value at address: %d\n", *ptr)

    // Modify through pointer
    *ptr = 100
    fmt.Printf("a is now: %d\n", a)

    // Zero value for pointers
    var ptr2 *int
    fmt.Printf("Zero pointer: %v\n", ptr2)  // <nil>
}
```

**Key Difference**: Go has pointers but no pointer arithmetic. Pointers are safer and more restricted than C#.

## Operator Precedence

Go operator precedence (highest to lowest):

1. `()` - Parentheses
2. `.` `[]` `()` - Selector, index, call
3. `++` `--` `+` `-` `!` `^` `*` `&` `<-` - Unary operators
4. `*` `/` `%` - Multiplicative
5. `+` `-` - Additive
6. `<<` `>>` - Shift
7. `<` `<=` `>` `>=` - Comparison
8. `==` `!=` - Equality
9. `&` - Bitwise AND
10. `^` - Bitwise XOR
11. `|` - Bitwise OR
12. `&&` - Logical AND
13. `||` - Logical OR
14. `=` `+=` `-=` `*=` `/=` etc. - Assignment

### Examples
```go
package main

import "fmt"

func main() {
    // Precedence matters
    a := 2 + 3 * 4     // 14 (multiplication first)
    b := (2 + 3) * 4   // 20 (parentheses first)

    // Bitwise vs logical
    x := 0b1010
    y := 0b1100

    // & has higher precedence than |
    z := x & y | 0b0011  // (x & y) | 0011

    fmt.Printf("Results: %d, %d, %b\n", a, b, z)
}
```

## Expression Evaluation

Go evaluates expressions left-to-right with guaranteed short-circuiting for logical operators:

### Short-circuiting Examples
```go
package main

import "fmt"

func main() {
    // Short-circuit AND: stops if first is false
    if false && riskyFunction() {
        fmt.Println("Won't execute")
    }

    // Short-circuit OR: stops if first is true
    if true || riskyFunction() {
        fmt.Println("Won't call riskyFunction")
    }

    // Order matters for side effects
    x := 0
    if x == 0 || x++ > 0 {  // x++ never executes
        fmt.Println("x is still 0")
    }
}

func riskyFunction() bool {
    fmt.Println("riskyFunction called!")
    return true
}
```

## C# Comparison Summary

| Feature | C# | Go | Notes |
|---------|----|----|-------|
| Prefix increment | `++x` | ❌ Not supported | Only `x++` in Go
| Pointer arithmetic | ✅ Supported | ❌ Not supported | Go pointers are safer
| Nullable types | `int?` | ❌ Not built-in | Use pointers or special types
| Operator overloading | ✅ Supported | ❌ Not supported | Go doesn't allow custom operators
| `??` operator | ✅ Supported | ❌ Not supported | Use `if` or `else`
| Bitwise rotation | ✅ `<<`/`>>` | ❌ Not directly | Use bit manipulation
| Ternary operator | `?:` | ❌ Not supported | Use `if`/`else`

## Common Pitfalls

### 1. Postfix-only Increment/Decrement
```go
// C# code - works fine
int x = 5;
int y = ++x;  // y = 6, x = 6

// Go equivalent - doesn't work
// x := 5
// y := ++x  // COMPILER ERROR
```

### 2. No Operator Overloading
```go
// Can't do this in Go
// type MyInt int
// func (m MyInt) +(other MyInt) MyInt { ... }
```

### 3. No Ternary Operator
```go
// C#:
int max = a > b ? a : b;

// Go:
var max int
if a > b {
    max = a
} else {
    max = b
}
```

### 4. String Concatenation vs Addition
```go
// Go automatically handles string + int
str := "Value: " + strconv.Itoa(42)

// But this is NOT automatic
// str := "Value: " + 42  // COMPILER ERROR
```

### 5. Bitwise vs Logical Confusion
```go
// & is bitwise, not logical
// 0b1010 & 0b1100 = 0b1000 (8)
// Use && for logical AND
```

## Best Practices

### 1. Use Parentheses for Clarity
```go
// Good: explicit precedence
result := (a + b) * c

// Avoid: relying on implicit precedence
result := a + b * c  // May be confusing
```

### 2. Leverage Short-Circuiting Safely
```go
// Safe: order prevents errors
if index >= 0 && slice[index] == target {
    // Process
}

// Unsafe: might cause panic
if slice[index] == target && index >= 0 {
    // Potential out of bounds
}
```

### 3. Use Compound Assignments
```go
// Good: concise and clear
count += 1
flags |= ENABLED

// Avoid: verbose alternatives
count = count + 1
flags = flags | ENABLED
```

### 4. Be Explicit with Type Conversions
```go
// Good: clear conversions
result := float64(intValue) / 2.0

// Avoid: relying on implicit conversions
// result := intValue / 2.0  // Might truncate
```

### 5. Use Bit Clear for Flag Manipulation
```go
// Good: idiomatic Go
flags &^= FLAG_TO_CLEAR

// Alternative: more verbose
flags = flags &^ FLAG_TO_CLEAR
```

## Complete Example: Practical Usage

```go
package main

import (
    "fmt"
    "strconv"
)

// Example: Bit flags for feature control
const (
    FLAG_NONE   = 0
    FLAG_READ   = 1 << 0
    FLAG_WRITE  = 1 << 1
    FLAG_EXEC   = 1 << 2
    FLAG_ADMIN  = 1 << 3
)

func main() {
    // Basic arithmetic
    a := 15
    b := 4
    fmt.Printf("Arithmetic: %d + %d = %d, %d / %d = %d\n",
        a, b, a + b, a, b, a / b)

    // Comparison
    if a > b {
        fmt.Println("a is greater than b")
    }

    // Logical operators
    enabled := true
    hasPermission := false
    if enabled && hasPermission {
        fmt.Println("Access granted")
    } else {
        fmt.Println("Access denied")
    }

    // Bitwise operations
    permissions := FLAG_READ | FLAG_WRITE
    fmt.Printf("Permissions: %b\n", permissions)

    // Check if read permission is set
    if permissions & FLAG_READ != 0 {
        fmt.Println("Read permission is enabled")
    }

    // Remove write permission
    permissions &^= FLAG_WRITE
    fmt.Printf("After removing write: %b\n", permissions)

    // String operations
    name := "Go"
    version := 1.21
    description := name + " " + strconv.FormatFloat(version, 'f', 1, 64)
    fmt.Println(description)

    // Compound assignments
    count := 0
    count += 5
    count *= 2
    fmt.Printf("Count: %d\n", count)

    // Address operators
    value := 42
    ptr := &value
    fmt.Printf("Pointer: %p, Value: %d\n", ptr, *ptr)
}
```

This comprehensive guide should help C# developers understand Go operators and their differences from C#, with practical examples and best practices for effective Go programming.