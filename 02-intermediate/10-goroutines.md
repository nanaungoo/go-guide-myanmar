# 10 — Goroutines နှင့် Concurrency

> **အဆင့်:** 🟡 Intermediate
> **ကြာချိန်:** ၁.၅ နာရီ
> **ရည်ရွယ်ချက်:** Goroutines နှင့် Go concurrency model ကို နားလည်ပြီး concurrent code ရေးတတ်ရန်

---

## Concurrency vs Parallelism

| Concept | အဓိပ္ပာယ် |
|---------|----------|
| **Concurrency** | Tasks များကို တစ်ပြိုင်နက် ကိုင်တွယ်ခြင်း (structure) |
| **Parallelism** | Tasks များကို တစ်ပြိုင်နက် run ခြင်း (execution) |

## Goroutines

Goroutine သည် Go ၏ **lightweight thread** ဖြစ်ပါသည်။ OS thread ထက် memory အလွန် သက်သာပါသည် (2KB stack).

### Basic Goroutine

```go
func sayHello(name string) {
    fmt.Printf("Hello, %s!\n", name)
}

func main() {
    go sayHello("Aung")  // Goroutine ဖြင့် run
    go sayHello("Mg")    // Another goroutine

    time.Sleep(time.Second) // Wait (not ideal — channel သုံးပါ)
}
```

### Anonymous Goroutine

```go
go func() {
    fmt.Println("Running in goroutine")
}()

go func(name string) {
    fmt.Println("Hello,", name)
}("Aung")
```

### Multiple Goroutines

```go
func main() {
    for i := 0; i < 10; i++ {
        go func(n int) {
            fmt.Println("Goroutine:", n)
        }(i)
    }
    time.Sleep(time.Second)
}
```

> ⚠️ Closure တွင် loop variable capture မလုပ်ပါနှင့် — parameter အဖြစ် pass လုပ်ပါ။

## sync.WaitGroup

Goroutines များ ပြီးဆုံးသည်အထိ စောင့်ခြင်း:

```go
import "sync"

func worker(id int, wg *sync.WaitGroup) {
    defer wg.Done() // Counter decrement

    fmt.Printf("Worker %d starting\n", id)
    time.Sleep(time.Second)
    fmt.Printf("Worker %d done\n", id)
}

func main() {
    var wg sync.WaitGroup

    for i := 1; i <= 5; i++ {
        wg.Add(1) // Counter increment
        go worker(i, &wg)
    }

    wg.Wait() // Counter 0 ဖြစ်သည်အထိ စောင့်
    fmt.Println("All workers done")
}
```

## sync.Mutex

Shared data ကို safe ဖြစ်အောင် lock လုပ်ခြင်း:

```go
type SafeCounter struct {
    mu    sync.Mutex
    count int
}

func (c *SafeCounter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.count++
}

func (c *SafeCounter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.count
}

func main() {
    counter := SafeCounter{}
    var wg sync.WaitGroup

    for i := 0; i < 1000; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            counter.Increment()
        }()
    }

    wg.Wait()
    fmt.Println("Count:", counter.Value()) // 1000
}
```

## sync.RWMutex

Read-heavy workloads အတွက်:

```go
type Cache struct {
    mu   sync.RWMutex
    data map[string]string
}

func (c *Cache) Get(key string) (string, bool) {
    c.mu.RLock()         // Multiple readers allowed
    defer c.mu.RUnlock()
    val, ok := c.data[key]
    return val, ok
}

func (c *Cache) Set(key, value string) {
    c.mu.Lock()          // Exclusive lock
    defer c.mu.Unlock()
    c.data[key] = value
}
```

## sync.Once

တစ်ကြိမ်တည်းသာ run (initialization):

```go
var (
    instance *Database
    once     sync.Once
)

func GetDatabase() *Database {
    once.Do(func() {
        instance = &Database{}
        instance.Connect()
    })
    return instance
}
```

## Goroutine Leak Prevention

```go
// ❌ Leak — goroutine ဘယ်တော့မှ မပြီး
go func() {
    result := <-ch // ch မှ data ဘယ်တော့မှ မလာ
}()

// ✅ Safe — context ဖြင့် cancel
ctx, cancel := context.WithCancel(context.Background())
defer cancel()

go func() {
    select {
    case <-ctx.Done():
        return // Clean exit
    case result := <-ch:
        process(result)
    }
}()
```

## Race Detector

```bash
# Race condition စစ်ဆေးခြင်း
go run -race main.go
go test -race ./...
```

## Worker Pool Pattern

```go
func worker(id int, jobs <-chan int, results chan<- int) {
    for job := range jobs {
        fmt.Printf("Worker %d processing job %d\n", id, job)
        time.Sleep(time.Second)
        results <- job * 2
    }
}

func main() {
    jobs := make(chan int, 100)
    results := make(chan int, 100)

    // Start workers
    for w := 1; w <= 3; w++ {
        go worker(w, jobs, results)
    }

    // Send jobs
    for j := 1; j <= 9; j++ {
        jobs <- j
    }
    close(jobs)

    // Collect results
    for r := 1; r <= 9; r++ {
        fmt.Println("Result:", <-results)
    }
}
```

## Concurrency Best Practices

1. **Channel ဖြင့် communicate** — Shared memory ထက်
2. **WaitGroup သုံးပါ** — Goroutines ပြီးဆုံးသည်အထိ စောင့်ရန်
3. **Context ဖြင့် cancel** — Goroutine leak ကာကွယ်ရန်
4. **Race detector** — `-race` flag ဖြင့် test
5. **Don't create goroutines you can't stop**

## နောက်တစ်ဆင့်

Channels အကြောင်းကို [11 — Channels](./11-channels.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** Go Proverb: "Don't communicate by sharing memory; share memory by communicating."
