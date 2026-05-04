# 16 — Context နှင့် Cancellation

> **အဆင့်:** 🔴 Advanced
> **ကြာချိန်:** ၁ နာရီ
> **ရည်ရွယ်ချက်:** Go context package ကို နားလည်ပြီး request lifecycle ကိုင်တွယ်တတ်ရန်

---

## Context ဆိုတာ ဘာလဲ?

Context သည် **request-scoped data**, **deadlines**, **cancellation signals** များကို goroutines များကြား သယ်ဆောင်ပေးပါသည်။

## Context Types

```go
import "context"

// Background — root context (main, init, tests)
ctx := context.Background()

// TODO — placeholder (when unsure which context to use)
ctx := context.TODO()
```

## WithCancel

```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel() // Always call to release resources

go func(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            fmt.Println("Goroutine stopped:", ctx.Err())
            return
        default:
            fmt.Println("Working...")
            time.Sleep(500 * time.Millisecond)
        }
    }
}(ctx)

time.Sleep(2 * time.Second)
cancel() // Signal cancellation
time.Sleep(time.Second)
```

## WithTimeout

```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

select {
case <-time.After(10 * time.Second):
    fmt.Println("Operation completed")
case <-ctx.Done():
    fmt.Println("Timeout:", ctx.Err())
}
```

## WithDeadline

```go
deadline := time.Now().Add(3 * time.Second)
ctx, cancel := context.WithDeadline(context.Background(), deadline)
defer cancel()

select {
case <-time.After(5 * time.Second):
    fmt.Println("Done")
case <-ctx.Done():
    fmt.Println("Deadline exceeded:", ctx.Err())
}
```

## WithValue

```go
type contextKey string

const (
    userIDKey contextKey = "userID"
    traceIDKey contextKey = "traceID"
)

// Set value
ctx := context.WithValue(context.Background(), userIDKey, 42)
ctx = context.WithValue(ctx, traceIDKey, "abc-123")

// Get value
if userID, ok := ctx.Value(userIDKey).(int); ok {
    fmt.Println("User ID:", userID)
}
```

## HTTP Handler with Context

```go
func handler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()

    // Context ဖြင့် database query
    user, err := getUser(ctx, db, userID)
    if err != nil {
        if ctx.Err() == context.Canceled {
            // Client disconnected
            return
        }
        http.Error(w, err.Error(), http.StatusInternalServerError)
        return
    }

    json.NewEncoder(w).Encode(user)
}
```

## Database with Context

```go
func getUser(ctx context.Context, db *pgxpool.Pool, id int) (*User, error) {
    ctx, cancel := context.WithTimeout(ctx, 3*time.Second)
    defer cancel()

    var user User
    err := db.QueryRow(ctx,
        "SELECT id, name, email FROM users WHERE id = $1", id,
    ).Scan(&user.ID, &user.Name, &user.Email)

    if err != nil {
        if ctx.Err() == context.DeadlineExceeded {
            return nil, fmt.Errorf("query timeout: %w", ctx.Err())
        }
        return nil, err
    }
    return &user, nil
}
```

## Propagating Context

```go
func processOrder(ctx context.Context, orderID int) error {
    // Pass context to all downstream calls
    order, err := getOrder(ctx, orderID)
    if err != nil {
        return err
    }

    user, err := getUser(ctx, order.UserID)
    if err != nil {
        return err
    }

    if err := sendNotification(ctx, user.Email); err != nil {
        return err
    }

    return nil
}
```

## Context in Middleware

```go
func contextMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()

        // Add trace ID
        traceID := r.Header.Get("X-Trace-ID")
        if traceID == "" {
            traceID = uuid.New().String()
        }
        ctx = context.WithValue(ctx, traceIDKey, traceID)

        // Add timeout
        ctx, cancel := context.WithTimeout(ctx, 30*time.Second)
        defer cancel()

        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

## Context Best Practices

1. **context.Background() ကို main/init တွင်သာ** — Entry points
2. **First parameter** — `func DoSomething(ctx context.Context, ...)`
3. **Never store in struct** — Pass explicitly
4. **Always call cancel** — `defer cancel()`
5. **Check ctx.Err()** — Cancellation စစ်ဆေးရန်
6. **WithValue ကို သိပ်မသုံးပါနှင့်** — Request-scoped metadata အတွက်သာ

## နောက်တစ်ဆင့်

Performance အကြောင်းကို [17 — Performance နှင့် Profiling](./17-performance.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** Go Proverb: "Context is for cancellation, not for passing data." — WithValue ကို သိပ်မသုံးပါနှင့်။
