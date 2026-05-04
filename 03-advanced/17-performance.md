# 17 — Performance နှင့် Profiling

> **အဆင့်:** 🔴 Advanced
> **ကြာချိန်:** ၁.၅ နာရီ
> **ရည်ရွယ်ချက်:** Go application ၏ performance ကို analyze လုပ်ပြီး optimize လုပ်တတ်ရန်

---

## Benchmarks

### Basic Benchmark

```go
// math_test.go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(2, 3)
    }
}

func BenchmarkAddParallel(b *testing.B) {
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            Add(2, 3)
        }
    })
}
```

### Run Benchmarks

```bash
go test -bench=.                    # All benchmarks
go test -bench=BenchmarkAdd          # Specific
go test -bench=. -benchmem           # With memory stats
go test -bench=. -benchtime=5s       # Custom duration
go test -bench=. -count=5            # Multiple runs
```

### Benchmark Result Interpretation

```
BenchmarkAdd-8    1000000000    0.25 ns/op    0 B/op    0 allocs/op
│         │     │             │              │         │
│         │     │             │              │         └─ Allocations per op
│         │     │             │              └─ Bytes per op
│         │     │             └─ Nanoseconds per operation
│         │     └─ Iterations
│         └─ GOMAXPROCS
└─ Benchmark name
```

## Profiling

### CPU Profile

```bash
# Generate profile
go test -bench=. -cpuprofile=cpu.prof

# Analyze
go tool pprof cpu.prof

# Interactive commands
(pprof) top          # Top functions
(pprof) top20        # Top 20
(pprof) list Add     # Source-level view
(pprof) web          # Graphviz (needs graphviz installed)
```

### Memory Profile

```bash
go test -bench=. -memprofile=mem.prof
go tool pprof mem.prof

(pprof) top
(pprof) list funcName
(pprof) web
```

### HTTP Profiling (Production)

```go
import _ "net/http/pprof"

func main() {
    // Your app
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()

    // ... rest of app
}
```

```bash
# Collect profiles
go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30
go tool pprof http://localhost:6060/debug/pprof/heap
go tool pprof http://localhost:6060/debug/pprof/goroutine
```

### Trace

```bash
go test -trace=trace.out
go tool trace trace.out
```

## Memory Optimization

### Avoid Allocations

```go
// ❌ Allocates in loop
for i := 0; i < 1000000; i++ {
    s := make([]byte, 1024)
    process(s)
}

// ✅ Reuse buffer
buf := make([]byte, 1024)
for i := 0; i < 1000000; i++ {
    process(buf)
}

// ✅ sync.Pool for temporary objects
var pool = sync.Pool{
    New: func() interface{} {
        return make([]byte, 1024)
    },
}

buf := pool.Get().([]byte)
defer pool.Put(buf)
```

### String Concatenation

```go
// ❌ Slow — creates many intermediate strings
s := ""
for _, word := range words {
    s += word + " "
}

// ✅ Fast — strings.Builder
var b strings.Builder
for _, word := range words {
    b.WriteString(word)
    b.WriteByte(' ')
}
s := b.String()

// ✅ Also fast — bytes.Buffer
var buf bytes.Buffer
for _, word := range words {
    buf.WriteString(word)
    buf.WriteByte(' ')
}
s := buf.String()
```

### Slice Pre-allocation

```go
// ❌ May reallocate multiple times
var items []Item
for _, data := range rawData {
    items = append(items, process(data))
}

// ✅ Pre-allocate
items := make([]Item, 0, len(rawData))
for _, data := range rawData {
    items = append(items, process(data))
}
```

### Map Pre-allocation

```go
// ❌ Default size
m := make(map[string]int)

// ✅ Known size
m := make(map[string]int, 1000)
```

## Concurrency Performance

### Goroutine Pool

```go
func processAll(items []Item) []Result {
    numWorkers := runtime.NumCPU()
    jobs := make(chan Item, len(items))
    results := make(chan Result, len(items))

    // Start workers
    var wg sync.WaitGroup
    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for item := range jobs {
                results <- process(item)
            }
        }()
    }

    // Send jobs
    for _, item := range items {
        jobs <- item
    }
    close(jobs)

    // Wait and close results
    go func() {
        wg.Wait()
        close(results)
    }()

    // Collect
    var allResults []Result
    for r := range results {
        allResults = append(allResults, r)
    }
    return allResults
}
```

## Compilation Optimization

```bash
# Build with optimizations
go build -ldflags="-s -w" -o app main.go

# Size reduction
go build -ldflags="-s -w" -trimpath -o app main.go

# UPX compression (optional)
upx --best app
```

## Performance Checklist

| Practice | ရည်ရွယ်ချက် |
|----------|------------|
| ✅ Benchmarks | Measure before optimizing |
| ✅ CPU Profile | Find bottlenecks |
| ✅ Memory Profile | Find allocations |
| ✅ Race Detector | Find data races |
| ✅ Pre-allocate slices/maps | Reduce GC pressure |
| ✅ sync.Pool | Reuse objects |
| ✅ strings.Builder | Efficient string concat |
| ✅ Goroutine pools | Control concurrency |
| ✅ Avoid unnecessary copies | Use pointers |

## နောက်တစ်ဆင့်

Deployment အကြောင်းကို [18 — Deployment နှင့် Best Practices](./18-deployment.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** "Premature optimization is the root of all evil." — Benchmark မလုပ်ဘဲ optimize မလုပ်ပါနှင့်။
