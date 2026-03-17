# Go Keywords and Control Flow

## Overview

This guide covers all Go keywords and control flow constructs, with special emphasis on differences from C# that C# developers should be aware of.

## All 25 Go Keywords

```go
break        default      func         interface    select
case         defer        go           map          struct
chan         else         goto         package      switch
const        fallthrough  if           range        type
continue     for          import       return       var
```

### Keyword Categories

**Control Flow**: `break`, `case`, `continue`, `default`, `defer`, `else`, `fallthrough`, `for`, `go`, `goto`, `if`, `range`, `return`, `select`, `switch`

**Declarations**: `const`, `func`, `import`, `interface`, `map`, `package`, `struct`, `type`, `var`

**Concurrency**: `chan`, `go`, `select`

## Control Flow Constructs

### If/Else Statements

**C#**: `if (condition) { } else if (condition) { } else { }`

**Go**: `if condition { } else if condition { } else { }`

**Key Differences:**
- No parentheses around condition
- Braces are required even for single statements
- Can have initialization statement before condition

```go
if x := 10; x > 5 {
    fmt.Println("x is greater than 5")
} else if x == 5 {
    fmt.Println("x equals 5")
} else {
    fmt.Println("x is less than 5")
}
```

### For Loops

**Go has only one loop type: for**

**Basic for loop:**
```go
for i := 0; i < 10; i++ {
    fmt.Println(i)
}
```

**While loop simulation:**
```go
// C# while loop: while (condition) { }
for condition {
    // loop body
}

// C# do-while loop: do { } while (condition)
for {
    // loop body
    if !condition {
        break
    }
}
```

**Range-based for loop:**
```go
arr := []int{1, 2, 3, 4, 5}
for i, v := range arr {
    fmt.Printf("Index: %d, Value: %d\n", i, v)
}

// String iteration (Unicode code points)
str := "hello"
for i, r := range str {
    fmt.Printf("Index: %d, Rune: %c\n", i, r)
}
```

### Switch Statements

**C#**: `switch (expression) { case value: ...; break; default: ... }`

**Go**: `switch expression { case value: ...; default: ... }`

**Key Differences:**
- No fallthrough by default (use `fallthrough` keyword)
- Can switch on any type
- Cases don't need to be constants
- No `break` required

```go
switch i {
case 1:
    fmt.Println("one")
case 2:
    fallthrough  // explicit fallthrough
case 3:
    fmt.Println("two or three")
default:
    fmt.Println("other")
}

// Type switch
i := interface{}(42)
switch v := i.(type) {
case int:
    fmt.Printf("Integer: %d\n", v)
case string:
    fmt.Printf("String: %s\n", v)
default:
    fmt.Printf("Unknown type\n")
}
```

### Break and Continue

**Basic usage:**
```go
for i := 0; i < 10; i++ {
    if i == 5 {
        break  // exit loop
    }
    if i%2 == 0 {
        continue  // skip to next iteration
    }
    fmt.Println(i)
}
```

**Labels for nested loops:**
```go
Outer:
for i := 0; i < 5; i++ {
    for j := 0; j < 5; j++ {
        if i == 2 && j == 2 {
            break Outer  // break outer loop
        }
        fmt.Printf("(%d, %d)\n", i, j)
    }
}
```

## Unique Go Constructs

### Defer

**C# equivalent**: `finally` block or `using` statement

**Defers execution until surrounding function returns**

```go
func readFile(filename string) error {
    file, err := os.Open(filename)
    if err != nil {
        return err
    }
    defer file.Close()  // guaranteed to execute

    // read file contents
    return nil
}
```

**Multiple defers**: Execute in LIFO order
```go
func example() {
    defer fmt.Println("first")
    defer fmt.Println("second")
    defer fmt.Println("third")
    // Output: third, second, first
}
```

### Goroutines

**C# equivalent**: `Task.Run()` or `new Thread()`

```go
func process(data []int) {
    for _, v := range data {
        go func(val int) {
            // process value concurrently
            fmt.Printf("Processing %d\n", val)
        }(v)
    }
}
```

**Anonymous goroutine:**
```go
go func() {
    // concurrent work
    time.Sleep(2 * time.Second)
    fmt.Println("Done")
}()
```

### Channels

**C# equivalent**: `Channel<T>` or `BlockingCollection<T>`

**Channel declaration:**
```go
// Unbuffered channel
ch := make(chan int)

// Buffered channel
ch := make(chan int, 10)

// Channel of channels
ch := make(chan chan int)
```

**Channel operations:**
```go
// Sending and receiving
ch <- 42           // send
value := <-ch      // receive
value, ok := <-ch  // receive with check
```

**Select statement:**
```go
select {
case <-ch1:
    fmt.Println("Received from ch1")
case ch2 <- 42:
    fmt.Println("Sent to ch2")
case <-time.After(1 * time.Second):
    fmt.Println("timeout")
}
```

## Advanced Control Flow

### Panic and Recover

**C# equivalent**: Exceptions

```go
func riskyOperation() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Printf("Recovered from panic: %v\n", r)
        }
    }()

    // might panic
    if someCondition {
        panic("something went wrong")
    }
}
```

### Range Keyword

**C# equivalent**: `foreach`

```go
// Arrays and slices
arr := []int{1, 2, 3, 4, 5}
for i, v := range arr {
    fmt.Printf("Index: %d, Value: %d\n", i, v)
}

// Maps
m := map[string]int{"one": 1, "two": 2}
for key, value := range m {
    fmt.Printf("Key: %s, Value: %d\n", key, value)
}

// Channels
ch := make(chan int)
go func() {
    ch <- 1
    ch <- 2
    close(ch)
}()
for v := range ch {
    fmt.Println(v)
}
```

## Best Practices

### Control Flow

1. **Use if with initialization** for scoped variables:
   ```go
   if file, err := os.Open("file.txt"); err == nil {
       defer file.Close()
       // use file
   } else {
       // handle error
   }
   ```

2. **Prefer explicit over implicit**: No implicit conversions or type coercion

3. **Use range for iteration**: More idiomatic than index-based loops

4. **Handle all error cases**: No exceptions, always check errors

### Goroutines and Channels

1. **Don't start goroutines without knowing when they'll stop**: Always have a way to signal completion

2. **Use buffered channels when appropriate**: For producers that might block

3. **Close channels only from sender side**: Receiver should never close

4. **Use select with default for non-blocking operations**: Avoid deadlocks

### Defer

1. **Use defer for resource cleanup**: Files, locks, connections

2. **Be aware of defer cost**: Small overhead, but worth it for cleanup

3. **Don't defer in tight loops**: Can cause memory buildup

## C# vs Go Comparison Summary

| Feature | C# | Go | Go Advantage |
|---------|-----|-----|--------------|
| Loop | `for`, `while`, `do-while` | Only `for` | Simplicity |
| Exception | Try-catch | Panic-recover | Explicit error handling |
| Async | `async/await` | Goroutines+channels | Lightweight concurrency |
| Fallthrough | Not needed | Explicit `fallthrough` | More control |
| Resource cleanup | `using`, `finally` | `defer` | Guaranteed execution |
| Range iteration | `foreach` | `range` keyword | Works with channels |
| Switch | Requires `break` | No implicit fallthrough | Safer by default |

## Practical Examples

### Web Server with Goroutines

```go
package main

import (
    "fmt"
    "net/http"
    "time"
)

func handler(w http.ResponseWriter, r *http.Request) {
    ch := make(chan string)

    // Simulate concurrent operations
    go func() {
        time.Sleep(2 * time.Second)
        ch <- "database result"
    }()

    go func() {
        time.Sleep(1 * time.Second)
        ch <- "cache result"
    }()

    // Wait for first result
    select {
    case result := <-ch:
        fmt.Fprintf(w, "Result: %s", result)
    case <-time.After(3 * time.Second):
        fmt.Fprint(w, "timeout")
    }
}

func main() {
    http.HandleFunc("/", handler)
    http.ListenAndServe(":8080", nil)
}
```

### File Processing Pipeline

```go
func processFiles(files []string) error {
    // Create channels
    in := make(chan string)
    out := make(chan string)

    // Start goroutines
    go readFiles(files, in)
    go processData(in, out)
    go writeResults(out)

    return nil
}

func readFiles(files []string, out chan<- string) {
    defer close(out)
    for _, file := range files {
        data, err := os.ReadFile(file)
        if err != nil {
            log.Printf("Error reading %s: %v", file, err)
            continue
        }
        out <- string(data)
    }
}

func processData(in <-chan string, out chan<- string) {
    defer close(out)
    for data := range in {
        // process data
        processed := strings.ToUpper(data)
        out <- processed
    }
}

func writeResults(in <-chan string) {
    for result := range in {
        fmt.Println("Processed:", result)
    }
}
```

This comprehensive guide should help C# developers understand Go's unique control flow constructs and how they differ from what they're used to in C#.