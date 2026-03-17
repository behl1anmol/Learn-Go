# Go Error Handling for C# Developers

## Overview

Go's error handling philosophy is fundamentally different from C#'s exception-based model. In Go, **errors are values**, not control flow mechanisms. This guide will help C# developers understand Go's explicit error handling patterns and how to apply them effectively.

## Table of Contents
1. [Go's Error Handling Philosophy](#philosophy)
2. [Creating Errors](#creating-errors)
3. [Custom Error Types](#custom-errors)
4. [Error Wrapping](#wrapping)
5. [Error Checking Patterns](#patterns)
6. [Multiple Return Values](#multiple-returns)
7. [Panic vs Errors](#panic-vs-errors)
8. [Recover Mechanism](#recover)
9. [Defer with Error Handling](#defer)
10. [Best Practices](#best-practices)
11. [C# vs Go Comparison](#comparison)
12. [Common Pitfalls](#pitfalls)
13. [Real-World Scenarios](#scenarios)

## <a name="philosophy"></a>Go's Error Handling Philosophy

In C#, exceptions are the primary mechanism for handling errors. They can be thrown from anywhere and caught at any level in the call stack. Go takes a different approach:

- **Errors are values**: Errors are just regular values returned from functions
- **Explicit handling**: Errors must be explicitly checked and handled
- **No exceptions**: Go doesn't have exceptions (except for panic/recover)
- **Function contract**: Errors are part of the function's return signature

This design makes error handling predictable and visible in the code, unlike C#'s hidden control flow with exceptions.

## <a name="creating-errors"></a>Creating Errors

### Basic Error Creation

```go
// C#: throw new Exception("something went wrong");
// Go: create an error value
import "errors"
import "fmt"

// Simple error
err := errors.New("something went wrong")

// Formatted error with context
err := fmt.Errorf("failed to process file: %s", filename)

// Error with formatting verbs
err := fmt.Errorf("invalid input: expected int, got %T", value)
```

### When to Use Each

| Approach | Use Case | C# Equivalent |
|----------|----------|---------------|
| `errors.New()` | Simple, static error messages | `throw new Exception("message")` |
| `fmt.Errorf()` | Dynamic error messages with context | `throw new Exception("message with {variable}")` |

## <a name="custom-errors"></a>Custom Error Types

### Simple Custom Error

```go
// C#: public class CustomError : Exception { ... }
type CustomError struct {
    Msg  string
    Code int
}

func (e *CustomError) Error() string {
    return fmt.Sprintf("error %d: %s", e.Code, e.Msg)
}

// Usage
err := &CustomError{Msg: "invalid input", Code: 400}
```

### Error with Additional Context

```go
// C#: public class ValidationError : Exception { public string FieldName; ... }
type ValidationError struct {
    Field   string
    Message string
    Value   interface{}
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation failed for %s: %s", e.Field, e.Message)
}

// Usage
err := &ValidationError{
    Field:   "email",
    Message: "invalid format",
    Value:   userInput,
}
```

## <a name="wrapping"></a>Error Wrapping (Go 1.13+)

### Basic Wrapping

```go
// C#: throw new Exception("outer error", innerException)
// Go: wrap errors with context
import "fmt"

func readFile(path string) ([]byte, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        // Wrap with context - like C# innerException
        return nil, fmt.Errorf("failed to read file: %w", err)
    }
    return data, nil
}

func processFile(path string) error {
    data, err := readFile(path)
    if err != nil {
        // Check if it's a specific error type
        var pathErr *os.PathError
        if errors.As(err, &pathErr) {
            return fmt.Errorf("path error: %w", err)
        }
        return err
    }

    // Process data...
    return nil
}
```

### Unwrap and Inspect

```go
// C#: innerException.InnerException
// Go: errors.Unwrap(), errors.Is(), errors.As()

// Unwrap to get the original error
originalErr := errors.Unwrap(wrappedErr)

// Check if error matches a specific type
var notFoundErr *os.PathError
if errors.As(err, &notFoundErr) {
    // Handle specific error type
}

// Check if error contains a specific error value
if errors.Is(err, os.ErrNotExist) {
    // File not found
}
```

## <a name="patterns"></a>Error Checking Patterns

### Basic Error Check

```go
// C#: try { ... } catch (Exception ex) { ... }
// Go: explicit error check
result, err := someFunction()
if err != nil {
    // Handle error
    return nil, err
}
// Use result
```

### Error Check with Logging

```go
result, err := someFunction()
if err != nil {
    log.Printf("operation failed: %v", err)
    return nil, err
}
```

### Error Check with Custom Handling

```go
result, err := someFunction()
if err != nil {
    switch err.(type) {
    case *ValidationError:
        // Handle validation error
        return nil, fmt.Errorf("validation error: %w", err)
    case *PermissionError:
        // Handle permission error
        return nil, fmt.Errorf("access denied: %w", err)
    default:
        // Handle other errors
        return nil, fmt.Errorf("unexpected error: %w", err)
    }
}
```

## <a name="multiple-returns"></a>Multiple Return Values for Errors

Go's multiple return values are a key feature for error handling:

```go
// C#: bool TryParse(string input, out int result)
// Go: (result, error)

// Standard pattern
func parseInteger(input string) (int, error) {
    if input == "" {
        return 0, errors.New("empty input")
    }

    result, err := strconv.Atoi(input)
    if err != nil {
        return 0, fmt.Errorf("invalid integer: %w", err)
    }

    return result, nil
}

// Usage
value, err := parseInteger("123")
if err != nil {
    // Handle error
    return
}
// Use value
fmt.Println(value)
```

### Multiple Values Pattern

```go
// C#: (bool, string, Exception) TryOperation()
// Go: (result, data, error)

func complexOperation(input string) (string, int, error) {
    if input == "" {
        return "", 0, errors.New("empty input")
    }

    // Process...
    result := "processed: " + input
    count := len(input)

    return result, count, nil
}

// Usage
output, count, err := complexOperation("hello")
if err != nil {
    // Handle error
    return
}
fmt.Printf("Result: %s, Count: %d\n", output, count)
```

## <a name="panic-vs-errors"></a>Panic vs Errors

### When to Use Each

| Use Case | Go Approach | C# Equivalent |
|----------|-------------|---------------|
| Expected errors | Return error | Throw exception |
| Programming errors | panic | Throw exception |
| Resource exhaustion | Return error | Throw exception |
| Invalid arguments | Return error | Throw ArgumentException |

### Programming Errors (Panic)

```go
// C#: throw new InvalidOperationException("invalid state")
// Go: panic for unrecoverable errors

// Programming errors (should panic)
func validateInput(input string) {
    if input == "" {
        panic("input cannot be empty")
    }
}

// Division by zero - programming error
func divide(a, b int) int {
    if b == 0 {
        panic("division by zero")
    }
    return a / b
}
```

### Recover from Panic

```go
// C#: try { ... } catch (Exception) { ... }
// Go: recover mechanism

func safeOperation() (result int, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("recovered from panic: %v", r)
        }
    }()

    // Operation that might panic
    result = divide(10, 0)
    return result, nil
}
```

## <a name="recover"></a>Recover Mechanism

### Basic Recover

```go
func safeFunction() (interface{}, error) {
    defer func() {
        if r := recover(); r != nil {
            // Recover from panic
            fmt.Printf("Recovered from panic: %v\n", r)
        }
    }()

    // Code that might panic
    riskyOperation()

    return nil, nil
}
```

### Recover with Error Return

```go
func operationWithRecovery() (result string, err error) {
    defer func() {
        if r := recover(); r != nil {
            err = fmt.Errorf("operation failed: %v", r)
        }
    }()

    // This might panic
    result = riskyFunction()
    return result, nil
}
```

## <a name="defer"></a>Defer with Error Handling

### Resource Cleanup

```go
// C#: using (var file = new FileStream(...)) { ... }
// Go: defer for cleanup

func processFile(path string) error {
    file, err := os.Open(path)
    if err != nil {
        return err
    }
    defer file.Close() // Always closed, even if error occurs

    // Read data
    data, err := io.ReadAll(file)
    if err != nil {
        return err
    }

    // Process data...
    return nil
}
```

### Multiple Defers

```go
func complexOperation() error {
    db, err := sql.Open("mysql", dsn)
    if err != nil {
        return err
    }
    defer db.Close()

    tx, err := db.Begin()
    if err != nil {
        return err
    }
    defer tx.Rollback()

    // Perform operations...
    _, err = tx.Exec("INSERT INTO ...")
    if err != nil {
        return err
    }

    // Commit only if all operations succeed
    return tx.Commit()
}
```

## <a name="best-practices"></a>Error Handling Best Practices

### 1. Return Errors, Don't Panic

```go
// Bad: panicking on expected errors
func badDivide(a, b int) int {
    if b == 0 {
        panic("division by zero")
    }
    return a / b
}

// Good: return error
func goodDivide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}
```

### 2. Use Sentinel Errors for Known Conditions

```go
var (
    ErrNotFound = errors.New("not found")
    ErrPermission = errors.New("permission denied")
)

func findUser(id string) (*User, error) {
    if id == "" {
        return nil, ErrNotFound
    }

    // Implementation...
    return &User{}, nil
}

// Usage
user, err := findUser("123")
if err == ErrNotFound {
    // Handle not found case
    return nil, nil
}
```

### 3. Wrap Errors with Context

```go
// Bad: losing context
func badReadFile(path string) ([]byte, error) {
    data, err := os.ReadFile(path)
    return data, err // Lost context
}

// Good: wrap with context
func goodReadFile(path string) ([]byte, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, fmt.Errorf("failed to read %s: %w", path, err)
    }
    return data, nil
}
```

### 4. Handle Errors at Appropriate Level

```go
// Bad: handling errors too early
func badProcess() error {
    data, err := readConfig()
    if err != nil {
        return err // Too early, lost context
    }

    // More processing...
    return nil
}

// Good: handle at appropriate level
func goodProcess() error {
    data, err := readConfig()
    if err != nil {
        return fmt.Errorf("failed to read config: %w", err)
    }

    // More processing...
    return nil
}
```

## <a name="comparison"></a>C# vs Go Comparison

### Exception vs Error Value

```csharp
// C#: exception-based
public string ReadFile(string path)
{
    try
    {
        return File.ReadAllText(path);
    }
    catch (IOException ex)
    {
        // Handle or rethrow
        throw new ApplicationException("Failed to read file", ex);
    }
}

// Go: error-based
func ReadFile(path string) (string, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return "", fmt.Errorf("failed to read file: %w", err)
    }
    return string(data), nil
}
```

### Try-Catch vs Error Check

```csharp
// C#: try-catch
public bool TryParseInt(string input, out int result)
{
    try
    {
        result = int.Parse(input);
        return true;
    }
    catch
    {
        result = 0;
        return false;
    }
}

// Go: multiple return values
func ParseInt(input string) (int, error) {
    result, err := strconv.Atoi(input)
    if err != nil {
        return 0, fmt.Errorf("invalid integer: %w", err)
    }
    return result, nil
}
```

### Using vs Defer

```csharp
// C#: using statement
using (var file = new FileStream(path, FileMode.Open))
{
    // Use file
    // Automatically closed
}

// Go: defer
file, err := os.Open(path)
if err != nil {
    return err
}
defer file.Close()

// Use file
// Guaranteed to close
```

## <a name="pitfalls"></a>Common Pitfalls for C# Developers

### 1. Ignoring Errors

```go
// Bad: ignoring errors (C# developers might do this)
file, _ := os.Open("config.json") // DON'T DO THIS

// Good: always check errors
file, err := os.Open("config.json")
if err != nil {
    return err
}
```

### 2. Using Panic for Expected Errors

```go
// Bad: panicking on expected errors
func divide(a, b int) int {
    if b == 0 {
        panic("division by zero") // DON'T DO THIS
    }
    return a / b
}

// Good: return error
func divide(a, b int) (int, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}
```

### 3. Over-Using Recover

```go
// Bad: recovering everywhere
func everyFunction() {
    defer func() {
        recover() // DON'T DO THIS
    }()

    // Code
}

// Good: recover only at top level
func main() {
    defer func() {
        if r := recover(); r != nil {
            log.Printf("recovered: %v", r)
        }
    }()

    runApplication()
}
```

### 4. Mixing Error Handling Styles

```go
// Bad: inconsistent error handling
func inconsistent() (int, error) {
    // Some errors returned
    // Some panics
    // Some ignored
    return 0, nil
}

// Good: consistent error handling
func consistent() (int, error) {
    // All errors returned
    // No panics (except programming errors)
    return result, err
}
```

## <a name="scenarios"></a>Real-World Error Handling Scenarios

### 1. HTTP API Error Handling

```go
// C#: exception-based web API
[HttpGet("{id}")]
public IActionResult GetUser(int id)
{
    try
    {
        var user = _userService.GetById(id);
        return Ok(user);
    }
    catch (NotFoundException)
    {
        return NotFound();
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Failed to get user");
        return StatusCode(500);
    }
}

// Go: error-based web API
func getUser(w http.ResponseWriter, r *http.Request) {
    idStr := chi.URLParam(r, "id")
    id, err := strconv.Atoi(idStr)
    if err != nil {
        http.Error(w, "invalid id", http.StatusBadRequest)
        return
    }

    user, err := userService.GetById(id)
    if err != nil {
        if errors.Is(err, ErrNotFound) {
            http.Error(w, "user not found", http.StatusNotFound)
        } else {
            http.Error(w, "internal error", http.StatusInternalServerError)
        }
        return
    }

    json.NewEncoder(w).Encode(user)
}
```

### 2. Database Transaction Error Handling

```go
// C#: transaction with exceptions
public void UpdateUser(User user)
{
    using var transaction = _db.BeginTransaction();
    try
    {
        // Update operations
        transaction.Commit();
    }
    catch
    {
        transaction.Rollback();
        throw;
    }
}

// Go: transaction with error returns
func updateUser(user *User) error {
    db, err := sql.Open("mysql", dsn)
    if err != nil {
        return err
    }
    defer db.Close()

    tx, err := db.Begin()
    if err != nil {
        return err
    }
    defer tx.Rollback()

    // Update operations
    _, err = tx.Exec("UPDATE users SET ... WHERE id = ?", user.ID)
    if err != nil {
        return err
    }

    return tx.Commit()
}
```

### 3. Configuration Loading

```go
// C#: exception-based config loading
public Config LoadConfig()
{
    try
    {
        var json = File.ReadAllText("config.json");
        return JsonSerializer.Deserialize<Config>(json);
    }
    catch (Exception ex)
    {
        throw new ConfigurationException("Failed to load config", ex);
    }
}

// Go: error-based config loading
func LoadConfig() (*Config, error) {
    data, err := os.ReadFile("config.json")
    if err != nil {
        return nil, fmt.Errorf("failed to read config: %w", err)
    }

    var config Config
    err = json.Unmarshal(data, &config)
    if err != nil {
        return nil, fmt.Errorf("invalid config format: %w", err)
    }

    return &config, nil
}
```

## Conclusion

Go's error handling approach may seem verbose compared to C#'s exception model, but it offers several advantages:

- **Explicit control flow**: Errors are visible and must be handled
- **Predictable behavior**: No hidden exception throwing
- **Better performance**: No stack unwinding for common errors
- **Testability**: Errors can be easily mocked and tested

As a C# developer, embrace Go's philosophy: errors are just values, and handling them explicitly is a feature, not a bug. With practice, you'll find that Go's error handling leads to more robust and maintainable code.

## Additional Resources

- [Effective Go - Error Handling](https://golang.org/doc/effective_go#errors)
- [Go Blog - Error Handling](https://go.dev/blog/error-handling)
- [Go.dev - Errors Package](https://pkg.go.dev/errors)