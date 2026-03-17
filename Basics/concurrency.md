# Go Concurrency Basics for C# Developers

## Introduction

Go's concurrency model is one of its most powerful features. Unlike C#'s async/await pattern which focuses on asynchronous programming, Go's approach is based on **Communicating Sequential Processes (CSP)** - a model where concurrent threads communicate through channels rather than sharing memory. This guide will help C# developers understand Go's concurrency primitives and how they differ from .NET's asynchronous programming model.

---

## 1. Goroutines (Lightweight Threads)

### What are Goroutines?

Goroutines are lightweight threads managed by the Go runtime. They're cheaper than OS threads—creating a goroutine requires only ~2KB of memory initially (vs ~1MB for a thread). The Go scheduler multiplexes thousands of goroutines onto a small number of OS threads.

### C# Comparison

| C# | Go |
|-----|-----|
| `Task.Run()` or `async` methods | `go func()` |
| Thread Pool (managed) | Go Scheduler (M:N threading) |
| `Task<T>` return type | No return from goroutine directly |

### Example

**C#:**
```csharp
public async Task<string> FetchDataAsync()
{
    return await Task.Run(() => {
        Thread.Sleep(1000);
        return "data";
    });
}

// Multiple tasks
var tasks = new List<Task<string>>();
for (int i = 0; i < 5; i++)
{
    tasks.Add(FetchDataAsync());
}
await Task.WhenAll(tasks);
```

**Go:**
```go
package main

import (
    "fmt"
    "time"
)

func fetchData() string {
    time.Sleep(1 * time.Second)
    return "data"
}

func main() {
    // Start a goroutine with 'go' keyword
    go fetchData()  // Fire and forget - you won't get the result!

    // Need results? Use a channel (see next section)
    ch := make(chan string)
    go func() {
        time.Sleep(1 * time.Second)
        ch <- "data"
    }()

    result := <-ch  // Receive from channel
    fmt.Println(result)
}
```

---

## 2. Channels (Communication Between Goroutines)

Channels are the primary mechanism for communication between goroutines. They enforce the principle: **"Do not communicate by sharing memory; instead, share memory by communicating."**

### Key Characteristics

- **Type-safe**: `chan int`, `chan string`, etc.
- **First-class values**: Can be passed around like any other variable
- **Blocking by default**: Operations block until both sender and receiver are ready (for unbuffered channels)

### C# Comparison

| C# | Go |
|-----|-----|
| `BlockingCollection<T>` | `chan T` |
| `Channel<T>` (System.Threading.Channels) | `chan T` |
| `IAsyncEnumerable<T>` | Range of channels |

### Example

**Go:**
```go
package main

import "fmt"

func producer(ch chan string) {
    ch <- "Hello"  // Send - blocks until receiver is ready
    ch <- "World"
    close(ch)      // Close the channel when done
}

func main() {
    ch := make(chan string)  // Create channel

    go producer(ch)

    // Receive from channel
    for msg := range ch {  // Range automatically stops when channel is closed
        fmt.Println(msg)
    }
    // Output: Hello\nWorld
}
```

---

## 3. Channel Operations

### Send Operation
```go
ch <- value  // Blocks until someone receives
```

### Receive Operation
```go
value := <-ch          // Blocks until someone sends
value, ok := <-ch      // Non-blocking receive with ok check
```

The `ok` value is `false` if the channel is closed and empty.

### Close Operation
```go
close(ch)  // Only the sender should close a channel
```

After closing, you can still receive from the channel but not send. Receiving returns zero values after all sent values are consumed.

### Example with Close Detection

```go
package main

import "fmt"

func main() {
    ch := make(chan int, 3)

    go func() {
        ch <- 1
        ch <- 2
        ch <- 3
        close(ch)
    }()

    // Safe iteration
    for {
        val, ok := <-ch
        if !ok {
            fmt.Println("Channel closed")
            break
        }
        fmt.Println(val)
    }
}
```

---

## 4. Channel Types

### Unbuffered Channels (Synchronous)

**Definition**: Capacity = 0. Sender blocks until receiver is ready.

```go
ch := make(chan int)  // Unbuffered
```

**Use Case**: Synchronization between goroutines, guaranteed delivery.

```go
package main

import (
    "fmt"
    "time"
)

func worker(done chan bool) {
    fmt.Println("Working...")
    time.Sleep(1 * time.Second)
    done <- true  // Signal completion
}

func main() {
    done := make(chan bool)  // Unbuffered
    go worker(done)

    <-done  // Block until signal received
    fmt.Println("Done!")
}
```

### Buffered Channels (Asynchronous)

**Definition**: Capacity > 0. Sender blocks only when buffer is full.

```go
ch := make(chan int, 10)  // Buffered with capacity 10
```

**Use Case**: Producer-consumer patterns, batching, decoupling.

```go
package main

import "fmt"

func main() {
    ch := make(chan string, 3)  // Buffer size 3

    ch <- "A"  // Non-blocking - fits in buffer
    ch <- "B"
    ch <- "C"
    ch <- "D"  // Blocks here - buffer full, no receiver yet!

    fmt.Println(<-ch)  // Drained one slot
    fmt.Println("All sent without blocking after drain")
}
```

**Important Note**: Buffered channels do NOT create queues in the traditional sense. They're for smoothing bursts, not for unbounded asynchronous operation. Always handle blocking when buffer fills!

---

## 5. Select Statement for Multiple Channels

The `select` statement blocks until one of its cases can proceed. Similar to C#'s `Task.WhenAny` or `Select` with channels.

### Basic Example

```go
package main

import (
    "fmt"
    "time"
)

func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)

    go func() {
        time.Sleep(2 * time.Second)
        ch1 <- "from ch1"
    }()

    go func() {
        time.Sleep(1 * time.Second)
        ch2 <- "from ch2"
    }()

    // Wait for either channel
    select {
    case msg1 := <-ch1:
        fmt.Println(msg1)
    case msg2 := <-ch2:
        fmt.Println(msg2)
    case <-time.After(3 * time.Second):
        fmt.Println("Timeout!")
    }

    // Output: from ch2 (arrives first)
}
```

### Multiple Sends

```go
select {
case ch1 <- val1:
    fmt.Println("Sent to ch1")
case ch2 <- val2:
    fmt.Println("Sent to ch2")
default:  // Optional - makes select non-blocking
    fmt.Println("No channel ready")
}
```

### C# Comparison

```csharp
// C# - WaitAny equivalent
var tasks = new[] { task1, task2, task3 };
int completed = await Task.WhenAny(tasks);
```

---

## 6. WaitGroups for Synchronization

`sync.WaitGroup` waits for a collection of goroutines to finish. It's like `Task.WhenAll` in C#.

### Example

```go
package main

import (
    "fmt"
    "sync"
    "time"
)

func worker(id int, wg *sync.WaitGroup) {
    defer wg.Done()  // Decrements counter when function returns
    time.Sleep(time.Duration(id) * time.Second)
    fmt.Printf("Worker %d done\n", id)
}

func main() {
    var wg sync.WaitGroup

    for i := 1; i <= 3; i++ {
        wg.Add(1)  // Increment counter
        go worker(i, &wg)
    }

    wg.Wait()  // Block until counter reaches zero
    fmt.Println("All workers done")
}
```

### C# Comparison

```csharp
var tasks = new List<Task>();
for (int i = 0; i < 3; i++)
{
    tasks.Add(Task.Run(async () => {
        await Task.Delay(i * 1000);
        Console.WriteLine($"Worker {i} done");
    }));
}
await Task.WhenAll(tasks);
Console.WriteLine("All workers done");
```

---

## 7. Mutex for Shared State

While Go encourages communication via channels, sometimes you need to protect shared mutable state. Use `sync.Mutex` (or `sync.RWMutex`).

### Example

```go
package main

import (
    "fmt"
    "sync"
)

type Counter struct {
    mu    sync.Mutex
    value int
}

func (c *Counter) Increment() {
    c.mu.Lock()
    c.value++
    c.mu.Unlock()
}

func (c *Counter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.value
}

func main() {
    var wg sync.WaitGroup
    counter := &Counter{}

    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            counter.Increment()
            wg.Done()
        }()
    }

    wg.Wait()
    fmt.Printf("Final count: %d\n", counter.Value())  // Always 1000
}
```

### defer pattern for safety

```go
func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()  // Ensures unlock even on panic
    c.value++
}
```

### C# Comparison

```csharp
private readonly object _lock = new object();
private int _counter = 0;

public void Increment()
{
    lock (_lock)
    {
        _counter++;
    }
}
// Or use Interlocked.Increment for atomic operations
```

---

## 8. Context for Cancellation

`context.Context` carries deadlines, cancellation signals, and request-scoped values across API boundaries. Essential for managing long-running goroutines.

### Key Operations

- `context.WithCancel(parent)` - creates cancelable context
- `context.WithTimeout(parent, duration)` - auto-cancel after timeout
- `context.WithDeadline(parent, time)` - auto-cancel at specific time
- `ctx.Done()` returns channel that closes on cancellation

### Example: Cancellation

```go
package main

import (
    "context"
    "fmt"
    "time"
)

func worker(ctx context.Context, id int) {
    for {
        select {
        case <-ctx.Done():  // Context cancelled
            fmt.Printf("Worker %d: cancelled\n", id)
            return
        default:
            fmt.Printf("Worker %d: working...\n", id)
            time.Sleep(500 * time.Millisecond)
        }
    }
}

func main() {
    ctx, cancel := context.WithCancel(context.Background())

    go worker(ctx, 1)
    time.Sleep(2 * time.Second)

    fmt.Println("Main: cancelling workers")
    cancel()  // Signal cancellation
    time.Sleep(500 * time.Millisecond)
    fmt.Println("Main: done")
}
```

### Example: Timeout

```go
func fetchData() (string, error) {
    ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
    defer cancel()

    ch := make(chan string)
    go func() {
        time.Sleep(3 * time.Second)  // Simulates slow operation
        ch <- "data"
    }()

    select {
    case data := <-ch:
        return data, nil
    case <-ctx.Done():
        return "", fmt.Errorf("timeout: %w", ctx.Err())
    }
}
```

### C# Comparison

```csharp
using var cts = new CancellationTokenSource();
var task = Task.Run(async () => {
    while (!cts.Token.IsCancellationRequested)
    {
        await Task.Delay(500, cts.Token);
        Console.WriteLine("Working...");
    }
}, cts.Token);

await Task.Delay(2000);
cts.Cancel();
```

---

## 9. Goroutine Lifecycle Management

### Starting a Goroutine

```go
go functionName(args)           // Direct call
go func() { /* ... */ }()       // Anonymous function
go worker(ch)                   // With parameters
```

### Critical: Don't Leak Goroutines!

**Never** start a goroutine without ensuring it can exit:

❌ **Leaky:**
```go
func leaky() {
    ch := make(chan int)
    go func() {
        val := <-ch  // Blocks forever if no one sends
        fmt.Println(val)
    }()
    // Function returns, but goroutine lives forever
}
```

✅ **Fixed:**
```go
func fixed() {
    ch := make(chan int)
    go func() {
        val := <-ch
        fmt.Println(val)
    }()
    close(ch)  // Sends zero value then unblocks receiver
    // Or better: use context
}
```

### Best Practices

1. **Always provide an exit mechanism**: `context.Context`, `done` channel, or `sync.WaitGroup`
2. **Check for cancellation in long-running loops**
3. **Close resources** (network connections, files) when goroutine exits
4. **Use `defer`** for cleanup

```go
func robustWorker(ctx context.Context, conn net.Conn, wg *sync.WaitGroup) {
    defer wg.Done()
    defer conn.Close()  // Clean up

    for {
        select {
        case <-ctx.Done():
            return
        default:
            // Do work
        }
    }
}
```

---

## 10. Common Concurrency Patterns

### Pattern 1: Worker Pool

Distribute work among a fixed number of workers:

```go
package main

import (
    "fmt"
    "sync"
)

func worker(id int, jobs <-chan int, results chan<- int, wg *sync.WaitGroup) {
    defer wg.Done()
    for j := range jobs {
        fmt.Printf("Worker %d processing job %d\n", id, j)
        results <- j * 2
    }
}

func main() {
    jobs := make(chan int, 100)
    results := make(chan int, 100)

    var wg sync.WaitGroup

    // Start 3 workers
    for w := 1; w <= 3; w++ {
        wg.Add(1)
        go worker(w, jobs, results, &wg)
    }

    // Send jobs
    for j := 1; j <= 5; j++ {
        jobs <- j
    }
    close(jobs)  // Signal no more jobs

    // Wait for workers to finish
    wg.Wait()
    close(results)

    // Collect results
    for r := range results {
        fmt.Println(r)
    }
}
```

**C# Equivalent** (TPL Dataflow):
```csharp
var options = new ExecutionDataflowBlockOptions { MaxDegreeOfParallelism = 3 };
var worker = new ActionBlock<int>(job => {
    Console.WriteLine($"Processing {job}");
}, options);

for (int i = 1; i <= 5; i++)
    worker.Post(i);
worker.Complete();
await worker.Completion;
```

### Pattern 2: Fan-Out, Fan-In

Multiple goroutines process and send to single collector:

```go
func main() {
    jobs := make(chan int, 5)
    results := make(chan int, 5)

    // Fan-out: 3 workers
    for w := 1; w <= 3; w++ {
        go func(id int) {
            for j := range jobs {
                results <- j * id
            }
        }(w)
    }

    // Send jobs
    for j := 1; j <= 5; j++ {
        jobs <- j
    }
    close(jobs)

    // Fan-in: collect results (done in another goroutine)
    var wg sync.WaitGroup
    wg.Add(1)
    go func() {
        defer wg.Done()
        for r := range results {
            fmt.Println(r)
        }
    }()

    wg.Wait()
}
```

### Pattern 3: Pipeline

Chain of stages where data flows through:

```go
func generate(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        for _, n := range nums {
            out <- n
        }
        close(out)
    }()
    return out
}

func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            out <- n * n
        }
        close(out)
    }()
    return out
}

func main() {
    nums := generate(1, 2, 3, 4, 5)
    squares := square(nums)

    for s := range squares {
        fmt.Println(s)  // 1 4 9 16 25
    }
}
```

### Pattern 4: Broadcast (Multiple Receivers)

```go
func broadcast(msg string, receivers ...chan<- string) {
    for _, ch := range receivers {
        ch <- msg  // Send to all receivers
    }
}

func main() {
    ch1 := make(chan string, 1)
    ch2 := make(chan string, 1)
    ch3 := make(chan string, 1)

    go broadcast("Hello", ch1, ch2, ch3)

    fmt.Println(<-ch1)  // Hello
    fmt.Println(<-ch2)  // Hello
    fmt.Println(<-ch3)  // Hello
}
```

---

## 11. C# vs Go Concurrency Comparison

### Model Philosophy

| Aspect | C# (async/await) | Go |
|--------|-----------------|-----|
| **Model** | Async/Promise | CSP (Communicating Sequential Processes) |
| **Paradigm** | Async I/O operations | Concurrency as a first-class citizen |
| **Abstraction** | Tasks (objects) | Goroutines + Channels (language primitives) |
| **Threading** | OS thread pool, 1:1 | M:N scheduling (many goroutines on few threads) |
| **Communication** | Shared memory (with locks) or Channels (TPL Dataflow) | Channels only (preferred) |
| **Error Handling** | Exceptions | Error returns (panic/recover for exceptional cases) |
| **Cancellation** | CancellationToken | Context |

### Code Comparison

**C# - Concurrent API calls:**
```csharp
public async Task<List<string>> FetchAllAsync(IEnumerable<string> urls)
{
    var tasks = urls.Select(url => FetchAsync(url));
    return await Task.WhenAll(tasks);
}
```

**Go - Concurrent API calls:**
```go
func fetchAll(urls []string) []string {
    results := make([]string, len(urls))
    var wg sync.WaitGroup

    for i, url := range urls {
        wg.Add(1)
        go func(idx int, u string) {
            defer wg.Done()
            results[idx] = fetch(u)
        }(i, url)
    }

    wg.Wait()
    return results
}
```

### Key Mental Shift

1. **C#**: "Async all the way up" - await all async methods
2. **Go**: "Block when needed" - goroutines block on channel ops without thread blocking

**In Go, blocking on a channel doesn't block the underlying thread** - the scheduler can run other goroutines. This is why Go can safely have thousands of concurrent operations without overloading the OS.

---

## 12. Best Practices

### 1. Favor Channels Over Mutexes

✅ **Good:**
```go
func worker(data <-chan int, result chan<- int) {
    for d := range data {
        result <- process(d)
    }
}
```

❌ **Avoid when channels work better:**
```go
type Shared struct {
    mu sync.Mutex
    data []int
}
// Multiple workers accessing shared array with locks
```

### 2. Keep Goroutines Small and Focused

```go
// Good: Short-lived, single purpose
go func() {
    if err := doWork(); err != nil {
        log.Println(err)
    }
}()

// Bad: Monolithic goroutine
go func() {
    // 200 lines doing 10 different things
}()
```

### 3. Always Use Context for Cancellation

```go
func Process(ctx context.Context, req Request) (Response, error) {
    ctx, cancel := context.WithTimeout(ctx, 30*time.Second)
    defer cancel()
    // Use ctx in all called functions
}
```

### 4. Never Ignore Errors from Goroutines

They don't propagate automatically!

✅ **Handle errors:**
```go
func main() {
    errCh := make(chan error, 1)
    go func() {
        if err := riskyTask(); err != nil {
            errCh <- err
        }
    }()

    if err := <-errCh; err != nil {
        log.Fatal(err)
    }
}
```

### 5. Close Channels from Sender Side Only

✅ **Good:**
```go
go func() {
    defer close(ch)  // Sender closes
    for _, item := range items {
        ch <- item
    }
}()
```

❌ **Bad:**
```go
// Receiver closing - breaks 'for range' semantics
go func() {
    for val := range ch {
        if val == 0 {
            close(ch)  // DON'T DO THIS
        }
    }
}()
```

### 6. Use Buffered Channels Judiciously

- Size 1: synchronization or one-element buffering
- Size N: expected burst capacity
- Never unbounded (use a worker pool instead)

### 7. Check Channel Closures in Loops

```go
for val := range ch {
    // Safe - exits when ch closed
}

// vs

for {
    select {
    case val, ok := <-ch:
        if !ok {
            return  // Channel closed
        }
        // use val
    }
}
```

---

## 13. Common Pitfalls & Deadlock Prevention

### Pitfall 1: Goroutine Leaks

**Problem**: Goroutine blocks forever on channel, never exits.

**Prevention**: Always pair channel operations with exits.

```go
func safeGoroutine(ctx context.Context) {
    ch := make(chan int)
    select {
    case <-ch:
        // received
    case <-ctx.Done():
        return  // Exit on cancellation
    }
}
```

### Pitfall 2: Closing Channels Too Early

**Problem**: Panic when sending to closed channel.

**Rule**: Only senders close channels. Never close from multiple goroutines.

```go
ch := make(chan int)
go producer(ch)  // producer closes
go consumer(ch)  // consumer only receives

// If multiple producers, close from one coordinator:
coordinator:
    for p := range producers {
        // transitively forward p's output
        if last {
            close(ch)
            break coordinator
        }
    }
```

### Pitfall 3: Deadlock from Circular Waits

```go
ch1 := make(chan int)
ch2 := make(chan int)

go func() {
    ch1 <- 1      // waits for receiver
    <-ch2          // waits for sender
}()

go func() {
    <-ch1          // waits for sender
    ch2 <- 2      // waits for receiver
}()
// DEADLOCK: Both goroutines waiting on each other!
```

**Fix**: Use buffered channels or restructure logic.

### Pitfall 4: Ignoring `context.Context` in Loops

❌ **No timeout:**
```go
for {
    select {
    case data := <-ch:
        process(data)
    // No cancellation check!
    }
}
```

✅ **With cancellation:**
```go
for {
    select {
    case data := <-ch:
        process(data)
    case <-ctx.Done():
        return
    }
}
```

### Pitfall 5: Using Unsynchronized Maps

❌ **Panic risk:**
```go
m := make(map[int]string)
go func() { m[1] = "a" }()
go func() { m[2] = "b" }()  // Data race!
```

✅ **Use sync.Map or mutex:**
```go
var mu sync.RWMutex
m := make(map[int]string)

go func() {
    mu.Lock()
    m[1] = "a"
    mu.Unlock()
}()
```

### Pitfall 6: Forgetting `wg.Done()`

Use `defer wg.Done()` immediately after `wg.Add(1)`:

```go
wg.Add(1)
go func() {
    defer wg.Done()  // Guaranteed even on panic
    // work
}()
```

### Pitfall 7: Race Conditions on Shared Variables

**Detect with:** `go run -race yourprogram.go`

```go
var counter int
go func() { counter++ }()
go func() { counter++ }()  // Race condition!
```

**Fix**: Use channels, mutex, or atomic operations:

```go
import "sync/atomic"
atomic.AddInt64(&counter, 1)
```

### Detecting Deadlocks

Go runtime automatically detects deadlocks when all goroutines are blocked:

```bash
fatal error: all goroutines are asleep - deadlock!
```

**Debug with**: `GODEBUG=schedtrace=1000 go run program.go` or visualize with `go tool trace`.

---

## 14. Quick Reference Cheatsheet

| Need | Go Solution |
|------|-------------|
| Run task in background | `go fn()` |
| Wait for completion | `sync.WaitGroup` or channel |
| Communicate result | Channel (`<-`) |
| Timeout | `context.WithTimeout` |
| Cancel all | `context.WithCancel` |
| Protect shared state | `sync.Mutex` or `sync.RWMutex` |
| Atomic operations | `sync/atomic` package |
| Multiple receivers | Buffered channel or fan-out |
| Worker pool | Fixed goroutines + job channel |
| Pipeline | Chain functions returning channels |
| Broadcast to many | Multiple goroutines from same channel |
| Select on multiple | `select { case <-ch1: ..., case <-ch2: ... }` |

---

## 15. Summary

Go's concurrency model differs fundamentally from C#'s async/await:

1. **Goroutines** are cheap, user-space threads multiplexed onto OS threads
2. **Channels** are the primary communication mechanism (preferred over shared memory)
3. **Select** handles multiple channel operations (like `Task.WhenAny`)
4. **WaitGroup** waits for multiple goroutines (like `Task.WhenAll`)
5. **Mutex** protects shared state when needed
6. **Context** carries cancellation and deadlines
7. **Always plan for goroutine exit** to avoid leaks

The Go philosophy: **"Don't share memory to communicate; share memory by communicating."**

Start with channels, only use mutexes when channels become awkward, and always provide cancellation paths for long-running operations.
