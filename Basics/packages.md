# Go Package System

This document covers Go's package system, including modules, imports, and the Go workspace structure, with comparisons to C# for developers transitioning from .NET.

## Overview

Go uses a **package-based** module system that's different from C#'s project and assembly model.

**Key Differences from C#:**
- No namespaces - Go uses packages instead
- No `using` aliases for imports (except with renaming)
- No project references - use Go modules
- No NuGet package manager (use Go modules + `go get`)

## Package Declaration

Every Go file starts with a package declaration:

```go
package main

package utils

package models
```

**Rules:**
- Package name should be lowercase, single word if possible
- All files in a directory must have the same package name
- `main` package indicates an executable program

**C# Comparison:** Similar to C#'s `namespace` but simpler and more restrictive.

## Imports

```go
// Single import
import "fmt"

// Multiple imports (grouped)
import (
    "fmt"
    "math"
    "strings"
)

// Aliased imports
import f "fmt"  // f is now an alias for fmt

// Dot imports (rare, use sparingly)
import . "fmt"  // allows fmt.Println() as Println()

// Blank imports (for side effects)
import _ "github.com/lib/pq" // registers PostgreSQL driver
```

**C# Comparison:** Similar to C#'s `using` but Go doesn't have `using static` or `using alias` in the same way.

## Module System

Go uses modules for dependency management:

```bash
# Initialize a module
$ go mod init example.com/myproject

# Add dependencies
$ go get github.com/lib/pq

# Update dependencies
$ go get -u

# Remove unused dependencies
$ go mod tidy
```

**C# Comparison:** Similar to C#'s NuGet package management but integrated into the Go toolchain.

## Module Structure

```
myproject/
├── go.mod          # Module definition
├── go.sum          # Dependency checksums
├── main.go        # Entry point
├── cmd/
│   └── myapp/
│       └── main.go
├── pkg/
│   └── utils/
│       └── helpers.go
└── internal/
    └── models/
        └── user.go
```

**C# Comparison:** Similar to C#'s solution structure but Go uses directories as packages.

## Package Visibility

Go uses **case sensitivity** for visibility:

```go
// Exported (public) - starts with uppercase
func PublicFunction() {}
type PublicType struct {}
const PublicConstant = 42
var PublicVariable = 0

// Unexported (private) - starts with lowercase
func privateFunction() {}
type privateType struct {}
const privateConstant = 42
var privateVariable = 0
```

**C# Comparison:** C# uses `public`/`private` keywords; Go uses case sensitivity.

## Import Paths

```go
// Standard library
import "fmt"
import "net/http"

// Third-party
import "github.com/lib/pq"

// Local packages
import "example.com/myproject/pkg/utils"
import "example.com/myproject/internal/models"
```

**C# Comparison:** Similar to C#'s assembly references but Go uses URLs as import paths.

## Module Files

### go.mod

```mod
go 1.21

module example.com/myproject

require (
    github.com/lib/pq v1.10.0
    github.com/gorilla/mux v1.8.0
)

require (
    golang.org/x/net v0.7.0 // indirect
)
```

### go.sum

```
github.com/lib/pq v1.10.0 h1:abc123...
github.com/lib/pq v1.10.0/go.mod h1:def456...
```

**C# Comparison:** Similar to C#'s `.csproj` and `.nuget` files but more lightweight.

## Package Organization

### Good Practices

```go
// Good package structure
package utils

// Good function names
type Item struct {
    Price float64
}

func CalculateTotal(items []Item) float64
func FormatDate(t time.Time) string

// Good type names
type User struct {}
type Database struct {}

// Good constant names
const MaxRetries = 5
const DefaultTimeout = 30 * time.Second
```

### Bad Practices

```go
// Bad package names
package helper
package util
package common

// Bad function names
func Calc(items []Item) float64 // too short
func DoSomething()              // too vague

// Bad type names
type T struct {} // meaningless
```

**C# Comparison:** Similar to C#'s naming conventions but Go is more strict about package names.

## Internal Packages

Go has special `internal` directory for packages that shouldn't be imported by external modules:

```
myproject/
├── internal/
│   └── models/
│       └── user.go
└── cmd/
    └── myapp/
        └── main.go
```

**C# Comparison:** Similar to C#'s `internal` access modifier but at the package level.

## Vendoring

Go modules handle dependencies automatically, but you can vendor them:

```bash
# Vendor dependencies
$ go mod vendor

# Use vendor directory
$ go build -mod=vendor
```

**C# Comparison:** Similar to C#'s `packages` directory but more integrated into the Go toolchain.

## Package Documentation

```go
// Package-level documentation
// Package utils provides common utility functions.
package utils

// Function documentation
// CalculateTotal returns the sum of all item prices.
func CalculateTotal(items []Item) float64 {
    // ...
}
```

**C# Comparison:** Similar to C#'s XML documentation comments.

## Common Go Packages

### Standard Library

```go
// fmt - formatting and I/O
import "fmt"

// net/http - HTTP client/server
import "net/http"

// encoding/json - JSON encoding/decoding
import "encoding/json"

// database/sql - SQL database interface
import "database/sql"

// os - operating system functionality
import "os"
```

### Popular Third-Party Packages

```go
// HTTP routing
import "github.com/gorilla/mux"

// Database drivers
import "github.com/lib/pq"           // PostgreSQL
import "github.com/go-sql-driver/mysql" // MySQL

// Logging
import "github.com/sirupsen/logrus"

// Configuration
import "github.com/spf13/viper"
```

## Best Practices

### Package Design

```go
// Good package design
package database

// Focus on single responsibility
type Database struct {}
func (db *Database) Connect() error
func (db *Database) Query(query string) (*sql.Rows, error)

// Clear API surface
func NewDatabase(config Config) (*Database, error)
```

### Import Organization

```go
// Good import organization
import (
    "fmt"
    "net/http"

    "github.com/gorilla/mux"
    "github.com/lib/pq"
)
```

### Module Management

```go
// Keep go.mod clean
go mod tidy

go get -u  # update dependencies
go mod vendor  # vendor if needed
```

## Common Pitfalls

### 1. Import Cycles

```go
// ERROR: import cycle not allowed
package a
import "b"

package b
import "a"
```

### 2. Wrong Package Names

```go
// ERROR: package name doesn't match directory
package utils // but in directory "helpers"
```

### 3. Unused Imports

```go
// ERROR: imported but not used
import "fmt"
```

## Exercises

1. Create a simple Go module with multiple packages
2. Write a package that exports and imports functions
3. Use `go mod` to add a third-party dependency
4. Create an `internal` package and try to import it from outside
5. Write package-level documentation for your functions

Next, move on to the [Summary](summary.md) to review all concepts.