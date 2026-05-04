# 09 — Error Handling

> **အဆင့်:** 🟡 Intermediate
> **ကြာချိန်:** ၁ နာရီ
> **ရည်ရွယ်ချက်:** Go ၏ explicit error handling pattern ကို နားလည်ပြီး idiomatic ရေးတတ်ရန်

---

## Go Error Philosophy

Go တွင် **exceptions မရှိ** — errors များကို **explicitly handle** လုပ်ရပါသည်:

```go
result, err := doSomething()
if err != nil {
    // Handle error
    return err
}
// Use result
```

## error Interface

```go
type error interface {
    Error() string
}
```

### Error ဖန်တီးခြင်း

```go
import "errors"

// errors.New
err := errors.New("something went wrong")

// fmt.Errorf (formatted)
err := fmt.Errorf("user %d not found", userID)

// %w verb — error wrapping
err := fmt.Errorf("failed to fetch user: %w", originalErr)
```

## Error Handling Patterns

### Basic Pattern

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, errors.New("division by zero")
    }
    return a / b, nil
}

result, err := divide(10, 0)
if err != nil {
    fmt.Println("Error:", err)
    return
}
fmt.Println("Result:", result)
```

### Multiple Return Values

```go
func readConfig(path string) (*Config, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, fmt.Errorf("reading config: %w", err)
    }

    var config Config
    if err := json.Unmarshal(data, &config); err != nil {
        return nil, fmt.Errorf("parsing config: %w", err)
    }

    return &config, nil
}
```

### Error Checking Chain

```go
func processUser(id int) error {
    user, err := getUser(id)
    if err != nil {
        return fmt.Errorf("get user: %w", err)
    }

    profile, err := getProfile(user.ProfileID)
    if err != nil {
        return fmt.Errorf("get profile: %w", err)
    }

    if err := sendEmail(profile.Email); err != nil {
        return fmt.Errorf("send email: %w", err)
    }

    return nil
}
```

## Custom Error Types

```go
// ValidationError
type ValidationError struct {
    Field   string
    Message string
}

func (e *ValidationError) Error() string {
    return fmt.Sprintf("validation error: %s — %s", e.Field, e.Message)
}

// NotFoundError
type NotFoundError struct {
    Resource string
    ID       int
}

func (e *NotFoundError) Error() string {
    return fmt.Sprintf("%s with ID %d not found", e.Resource, e.ID)
}

// Usage
func getUser(id int) (*User, error) {
    user := db.FindByID(id)
    if user == nil {
        return nil, &NotFoundError{Resource: "User", ID: id}
    }
    return user, nil
}
```

## Error Wrapping (Go 1.13+)

```go
// %w ဖြင့် wrap
func readData(path string) error {
    f, err := os.Open(path)
    if err != nil {
        return fmt.Errorf("readData: %w", err)
    }
    defer f.Close()
    // ...
}

// errors.Is — check specific error
if errors.Is(err, os.ErrNotExist) {
    fmt.Println("File does not exist")
}

// errors.As — extract typed error
var pathErr *os.PathError
if errors.As(err, &pathErr) {
    fmt.Println("Path:", pathErr.Path)
    fmt.Println("Op:", pathErr.Op)
}
```

### Error Chain

```go
// Level 1
func openFile(path string) error {
    _, err := os.Open(path)
    if err != nil {
        return fmt.Errorf("openFile: %w", err)
    }
    return nil
}

// Level 2
func readConfig(path string) error {
    err := openFile(path)
    if err != nil {
        return fmt.Errorf("readConfig: %w", err)
    }
    return nil
}

// Level 3
func initApp() error {
    err := readConfig("config.json")
    if err != nil {
        return fmt.Errorf("initApp: %w", err)
    }
    return nil
}

// Check
err := initApp()
if errors.Is(err, os.ErrNotExist) {
    // File not found — can handle at any level
}
```

## Sentinel Errors

```go
var (
    ErrNotFound   = errors.New("not found")
    ErrForbidden  = errors.New("forbidden")
    ErrValidation = errors.New("validation failed")
)

func getUser(id int) (*User, error) {
    if id <= 0 {
        return nil, ErrValidation
    }
    user := db.Find(id)
    if user == nil {
        return nil, ErrNotFound
    }
    return user, nil
}

// Check sentinel
err := getUser(0)
if errors.Is(err, ErrNotFound) {
    // Handle not found
}
```

## Panic နှင့် Recover

```go
// Panic — unrecoverable error (programmer error)
func mustParseInt(s string) int {
    n, err := strconv.Atoi(s)
    if err != nil {
        panic(fmt.Sprintf("mustParseInt: %v", err))
    }
    return n
}

// Recover — catch panic
func safeFunction() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("Recovered:", r)
        }
    }()

    panic("something went wrong")
}
```

> ⚠️ **Panic ကို error handling အတွက် မသုံးပါနှင့်** — programming errors, initialization failures အတွက်သာ သုံးပါ။

## Defer + Error

```go
func writeFile(path string, data []byte) (err error) {
    f, err := os.Create(path)
    if err != nil {
        return err
    }
    defer func() {
        closeErr := f.Close()
        if err == nil {
            err = closeErr
        }
    }()

    _, err = f.Write(data)
    return err
}
```

## Errors Best Practices

1. **`if err != nil` ကို ချက်ချင်း check** — Error ကို ချက်ချင်း handle လုပ်ပါ
2. **Error context ထည့်ပါ** — `%w` ဖြင့် wrap လုပ်ပါ
3. **Custom error types** — Error type အလိုက် handle ခွဲပါ
4. **Sentinel errors** — Package-level constants အဖြစ် define
5. **Don't panic** — Return error instead
6. **Log once** — Error ကို handle လုပ်တဲ့နေရာမှာ log ပါ

## နောက်တစ်ဆင့်

Goroutines အကြောင်းကို [10 — Goroutines နှင့် Concurrency](./10-goroutines.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** Go Proverb: "Don't just check errors, handle them gracefully." — Error ကို ဖမ််းပြီး ignore မလုပ်ပါနှင့်။
