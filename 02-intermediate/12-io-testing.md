# 12 — File I/O နှင့် Testing

> **အဆင့်:** 🟡 Intermediate
> **ကြာချိန်:** ၁.၅ နာရီ
> **ရည်ရွယ်ချက်:** File operations နှင့် Go testing framework ကို တတ်မြောက်ရန်

---

## File Read/Write

### Read File (Simple)

```go
import "os"

// Read entire file
data, err := os.ReadFile("config.json")
if err != nil {
    log.Fatal(err)
}
fmt.Println(string(data))
```

### Write File

```go
// Write (create/overwrite)
err := os.WriteFile("output.txt", []byte("Hello, Go!"), 0644)
if err != nil {
    log.Fatal(err)
}
```

### File Operations with os Package

```go
// Create file
f, err := os.Create("output.txt")
if err != nil { log.Fatal(err) }
defer f.Close()

// Write
f.WriteString("Line 1\n")
f.Write([]byte("Line 2\n"))

// Read with scanner
f, err = os.Open("output.txt")
if err != nil { log.Fatal(err) }
defer f.Close()

scanner := bufio.NewScanner(f)
for scanner.Scan() {
    fmt.Println(scanner.Text())
}
```

### io.Reader / io.Writer

```go
// Reader interface
func processReader(r io.Reader) {
    buf := make([]byte, 1024)
    n, err := r.Read(buf)
    if err != nil && err != io.EOF {
        log.Fatal(err)
    }
    fmt.Println(string(buf[:n]))
}

// Writer interface
func processWriter(w io.Writer) {
    w.Write([]byte("Hello from writer"))
}

// Works with files, network, strings, etc.
processReader(os.Stdin)
processReader(strings.NewReader("Hello"))
processWriter(os.Stdout)
processWriter(&bytes.Buffer{})
```

### Copy

```go
// File copy
src, err := os.Open("source.txt")
if err != nil { log.Fatal(err) }
defer src.Close()

dst, err := os.Create("dest.txt")
if err != nil { log.Fatal(err) }
defer dst.Close()

n, err := io.Copy(dst, src)
fmt.Printf("Copied %d bytes\n", n)
```

### Directory Operations

```go
// Create directory
os.MkdirAll("path/to/dir", 0755)

// Read directory
entries, err := os.ReadDir(".")
for _, entry := range entries {
    fmt.Println(entry.Name(), entry.IsDir())
}

// Walk directory
filepath.WalkDir(".", func(path string, d fs.DirEntry, err error) error {
    if err != nil { return err }
    fmt.Println(path, d.IsDir())
    return nil
})

// Remove
os.Remove("file.txt")
os.RemoveAll("directory/")
```

## Testing

### Basic Test

```go
// math.go
package math

func Add(a, b int) int {
    return a + b
}

// math_test.go
package math

import "testing"

func TestAdd(t *testing.T) {
    result := Add(2, 3)
    if result != 5 {
        t.Errorf("Add(2, 3) = %d; want 5", result)
    }
}
```

### Run Tests

```bash
go test                    # Current package
go test ./...              # All packages
go test -v                 # Verbose output
go test -run TestAdd       # Specific test
go test -count=1           # Disable cache
```

### Table-driven Tests

```go
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        expected int
    }{
        {"positive", 2, 3, 5},
        {"negative", -1, -2, -3},
        {"zero", 0, 0, 0},
        {"mixed", -1, 5, 4},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := Add(tt.a, tt.b)
            if result != tt.expected {
                t.Errorf("Add(%d, %d) = %d; want %d",
                    tt.a, tt.b, result, tt.expected)
            }
        })
    }
}
```

### Test Helpers

```go
func TestCreateUser(t *testing.T) {
    // Helper function
    setup := func(t *testing.T) *UserService {
        t.Helper() // Mark as helper
        db := setupTestDB(t)
        return NewUserService(db)
    }

    service := setup(t)
    user, err := service.Create("Aung", "aung@test.com")
    if err != nil {
        t.Fatalf("Create failed: %v", err)
    }
    if user.Name != "Aung" {
        t.Errorf("Name = %s; want Aung", user.Name)
    }
}
```

### Test Fixtures (Setup/Teardown)

```go
func TestMain(m *testing.M) {
    // Setup
    db := setupTestDB()

    // Run tests
    code := m.Run()

    // Teardown
    db.Close()

    os.Exit(code)
}
```

### Benchmarks

```go
func BenchmarkAdd(b *testing.B) {
    for i := 0; i < b.N; i++ {
        Add(2, 3)
    }
}

// Run: go test -bench=. -benchmem
```

### Example Tests

```go
func ExampleAdd() {
    fmt.Println(Add(2, 3))
    // Output: 5
}
```

### Test Coverage

```bash
go test -cover                # Coverage percentage
go test -coverprofile=coverage.out
go tool cover -html=coverage.out  # HTML report
```

### Fuzzing (Go 1.18+)

```go
func FuzzAdd(f *testing.F) {
    f.Add(2, 3)     // Seed corpus
    f.Add(-1, -2)

    f.Fuzz(func(t *testing.T, a, b int) {
        result := Add(a, b)
        // Invariant checks
        if Add(a, b) != Add(b, a) {
            t.Error("Add should be commutative")
        }
    })
}

// Run: go test -fuzz=FuzzAdd -fuzztime=30s
```

## Testing Best Practices

1. **Table-driven tests** — ဥပမာ များစွာကို တစ်ပြိုင်နက် test
2. **Test file naming** — `*_test.go` suffix
3. **Package-level tests** — `_test` package suffix (black-box)
4. **Coverage** — 80%+ target
5. **Benchmarks** — Performance critical code

## နောက်တစ်ဆင့်

Generics အကြောင်းကို [13 — Generics](../03-advanced/13-generics.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** `go test -race ./...` ကို CI pipeline ထဲမှာ ထည့်ပါ — race conditions ဖမ်းမိပါမည်။
