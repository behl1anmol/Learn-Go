# Go Data Types

This document provides a comprehensive overview of Go's type system, designed to help C# .NET developers understand the differences and similarities.

## Type System Overview

Go is a **statically typed** language with **type inference**, similar to C#'s `var` but with more pervasive usage. All variables have a fixed type at compile time.

**Key Differences from C#:**
- Go has only **25 keywords** and simplifies complex type hierarchies
- No classes - Go uses `struct` + `interface` composition
- No inheritance - Go uses composition and interfaces
- No generics until Go 1.18 (now available but simpler than C# generics)

## Basic Types

Go's basic types include:

| Category     | Type               | Description                      |
|--------------|--------------------|----------------------------------|
| Boolean      | `bool`             | true or false                     |
| Integer      | `int`, `uint`      | Platform-dependent (32 or 64-bit) |
| Integers     | `int8`...`int64`   | Explicit bit sizes               |
| Unsigned     | `byte` (=`uint8`)  | 8-bit unsigned integer           |
| Floating     | `float32`, `float64` | IEEE-754 floating point          |
| Complex      | `complex64`, `complex128` | Complex numbers               |
| String       | `string`           | Immutable UTF-8 byte sequence    |
| Rune         | `rune` (=`int32`) | Unicode code point               |
| Note        | | |
|------------ |--------------------------------------------------|
| `int` size | 32-bit on 32-bit systems, 64-bit on 64-bit systems |
| `int` vs `int64` | Always be explicit about sizes - don't assume!     |

**C# Comparison:**

| C# Type | Not Go Equivalent | Reason |
|---------|-------------------|--------|
| `int`   | `int` (but beware platform dependency) |
| `long`  | `int64` | Go has explicit sizing |
| `string`| `string` | But Go's is UTF-8 by default |
| `char`  | `rune` (Unicode) or `byte` (ASCII) | Go represents Unicode differently |
| `decimal` | No equivalent | Use `float64` or a big number library |
| `object`| `interface{}` | Everything implements empty interface |

## Type Zero Values

Every Go type has a zero value automatically assigned:

```go
var a int         // 0
var b float64     // 0.0
var c bool        // false
var d string      // "" (empty string)
var e *int        // nil
var f []int       // nil
var g map[string]int // nil
var h struct{}    // {} (all fields zeroed)

// For structs:
type Person struct {
    Name string // ""
    Age  int    // 0
}
var p Person  // p.Name == "", p.Age == 0
```

**C# Comparison:** C# structs have default constructors; Go structs zero-initialize all fields automatically.

## Composite Types

### Arrays

Fixed-size sequences of elements of the same type.

```go
// Declaration
var nums [3]int
nums = [3]int{1, 2, 3}

// Short declaration with implicit length
arr := [3]int{10, 20, 30}

// Array with ... compiler infers length
nums := [...]int{1, 2, 3, 4, 5} // length = 5

// Accessing elements
fmt.Println(arr[0]) // 10
arr[1] = 100

// Length
len(arr) // returns 3

// Arrays are values (copied when assigned or passed)
arr2 := arr // creates a copy, arr2 is independent
```

**Important Note:** In Go, **arrays are values**, not references. Passing a large array to a function copies it (like C# pass-by-value). For efficient passing, use pointers `*[N]int` or slices.

**C# Comparison:** In C#, arrays are reference types; in Go they are value types with fixed size.

### Slices

The **most common** sequence type. A slice is a reference to a portion of an array.

```go
// Create a slice from an array
arr := [5]int{1, 2, 3, 4, 5}
var s []int = arr[1:4] // elements 2,3,4 (cap=4, len=3)

// Or create directly
s := []int{1, 2, 3} // slice literal

// Or using make (allocate underlying array)
s = make([]int, 5)    // len=5, cap=5
s = make([]int, 2, 10) // len=2, cap=10

// Append to slice
s = append(s, 4, 5, 6)

// Slicing slices
s2 := s[2:5]
```

**Key Points:**
- Slices have **length** (`len`) and **capacity** (`cap`)
- `append()` may create a new underlying array if capacity exceeded
- Slices are **reference types** - copying shares underlying data

**C# Comparison:** Slices are like `List<T>` but more lightweight; they're essentially pointers to arrays with length metadata.

### Maps

Unordered key-value collections.

```go
// Declaration and initialization
var m map[string]int
m = make(map[string]int)
m["alice"] = 25

// Literal
m := map[string]int{
    "bob": 30,
    "carol": 35,
}

// Check if key exists
val, ok := m["david"]
if ok {
    fmt.Println("Found", val)
} else {
    fmt.Println("Not found")
}

// Delete
delete(m, "carol")

// Iterate
for key, value := range m {
    fmt.Printf("%s: %d\n", key, value)
}
```

**C# Comparison:** Similar to `Dictionary<K,V>` but Go's maps are reference types like C#'s.

### Structs

User-defined composite types. Like C# classes but without inheritance.

```go
// Define struct
type Person struct {
    Name string
    Age  int
    City string
}

// Create instance
p := Person{Name: "Alice", Age: 25, City: "NYC"}
p2 := Person{"Bob", 30, "LA"} // field order required

// Access fields
fmt.Println(p.Name)
p.Age = 26

// Pointer to struct
ptr := &p
fmt.Println(ptr.Age) // method call: ptr.Age automatically dereferenced

// Nested structs
type Address struct {
    Street string
    Zip    int
}

type Employee struct {
    Person      // embed (composition)
    Department string
    Salary     float64
}

// Anonymous fields can access embedder's methods/fields
e := Employee{
    Person: Person{Name: "Charlie", Age: 35, City: "Seattle"},
    Department: "Engineering",
}
fmt.Println(e.Name) // direct access to embedded Person.Name
```

**C# Comparison:**
- Structs vs Classes: Go structs are C# classes w/ no inheritance, only composition
- No `public`/`private` keywords - use case sensitivity
- Embedding vs inheritance - Go uses composition, C# favors inheritance

## Type Conversions

Go is **strongly typed** - explicit conversion required for unrelated types.

```go
import "strconv"

// Numeric conversions
var i int = 42
var f float64 = float64(i)  // explicit conversion required

// Between decimals and integers
f := 3.14
i := int(f) // truncates to 3

// String conversions
s := strconv.Itoa(123) // int to string
i, err := strconv.Atoi("123") // string to int
b := []byte("Hello") // string to []byte
s := string([]byte{72, 101, 108, 108, 111}) // ASCII to string

// Between compatible numeric types
var x uint = 42
var y int = 50
var z = x + int64(y) // must have same type or convert
```

**C# Comparison:** C# has implicit conversions for numeric widening; Go requires explicit conversions between all mismatched types.

## Type Inference

The `:=` operator infers type at compile time:

```go
// Type inference with :=
x := 5          // x is int
y := 5.5        // y is float64
z := "hello"    // z is string
ok := true      // ok is bool

// But inference uses the literal value
var n = 42      // n is int
var f = 3.14    // f is float64

// var without initializer requires explicit type
var s string    // s is string, zero value = ""
var i int       // i is int, zero value = 0

// Zero values for uninitialized variables
var j int   // 0
var b bool  // false
```

**C# Comparison:** C#'s `var` infers type at compile time too, but Go's type inference is even more pervasive and is the default declaration style inside functions.

## Type Switching

Check type at runtime:

```go
var i interface{} = 42

switch v := i.(type) {
case int:
    fmt.Printf("int: %d\n", v)
case float64:
    fmt.Printf("float64: %f\n", v)
case string:
    fmt.Printf("string: %s\n", v)
default:
    fmt.Printf("unknown: %T\n", v)
}
```

**C# Comparison:** Similar to C#'s `is` operator and pattern matching but with different syntax.

## Type Aliases

Go 1.9+ supports type aliases:

```go
// Alias - same underlying type, identical
type MyInt = int  // MyInt and int are interchangeable

// New defined type - distinct, requires conversion
type MyInt2 int   // MyInt2 is a new type, not assignment-compatible
```

## Special Types

### `interface{}` (Empty Interface)

Every type implements the empty interface (no methods). Acts like `object` in C#.

```go
func printAnything(v interface{}) {
    fmt.Println(v)
}

printAnything(42)        // OK
printAnything("hello")   // OK
printAnything(struct{}{}) // OK
```

**Caution:** Using `interface{}` loses type safety (similar to `object` in C#).

### `any` Type

Go 1.18 added `any` as an alias for `interface{}`.

```go
func process(v any) {
    // v can be any type
}
```

## Type Safety Features

- No implicit numeric conversions between different sizes
- No pointer arithmetic (except via `unsafe` package)
- No type-based exceptions (uses error returns)
- Compile-time type checking (no runtime RTTI except interfaces)

## Summary Table: Common C# to Go Type Mappings

| C# Type        | Go Equivalent    | notes                             |
|----------------|------------------|-----------------------------------|
| `byte`         | `byte`/`uint8`   | Go's bytes are uint8               |
| `sbyte`        | `int8`           | Signed 8-bit                      |
| `short`        | `int16`          |                                   |
| `ushort`       | `uint16`         |                                   |
| `int`          | `int`            | Platform-dependent (32 or 64-bit) |
| `uint`         | `uint`           | Platform-dependent                |
| `long`         | `int64`          |                                   |
| `ulong`        | `uint64`         |                                   |
| `float`        | `float32`        |                                   |
| `double`       | `float64`        |                                   |
| `decimal`      | N/A              | Use `big.Float` from math/big    |
| `bool`         | `bool`           |                                   |
| `char`         | `rune` (Unicode) or `byte` (ASCII) |
| `string`       | `string`         | UTF-8 encoded                     |
| `object`       | `interface{}`    |                                   |
| `dynamic`      | No equivalent    | Use `interface{}` + type switch  |
| `T[]` (array)  | `[N]T` (fixed) or `[]T` (slice) |
| `List<T>`      | `[]T` (slice)    |                                   |
| `Dictionary<K,V>`| `map[K]V`      |                                   |
| `Tuple`        | Multiple return  |                                   |

## Exercises

Try these exercises to reinforce your understanding:

1. Declare variables of each basic type with appropriate zero values
2. Create a `[]string` slice, append a few names, then iterate printing them
3. Define a `struct` with at least 3 fields, instantiate it, and modify fields
4. Convert between `int` and `string` using `strconv`
5. Write a type switch that handles at least 3 different possible types

Next, move on to [Variables & Constants](variables.md) for deep dive on declarations.