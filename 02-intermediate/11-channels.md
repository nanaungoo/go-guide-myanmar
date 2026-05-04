# 11 — Channels

> **အဆင့်:** 🟡 Intermediate
> **ကြာချိန်:** ၁ နာရီ
> **ရည်ရွယ်ချက်:** Channels ဖြင့် goroutines များကြား communicate လုပ်တတ်ရန်

---

## Channel ဆိုတာ ဘာလဲ?

Channel သည် goroutines များကြား **typed pipe** ဖြစ်ပါသည်။ Data ကို send/receive လုပ်နိုင်ပါသည်။

## Channel Types

### Unbuffered Channel

```go
ch := make(chan int) // Send လုပ်ပါက receive စောင့်ပါသည်

go func() {
    ch <- 42 // Send
}()

value := <-ch // Receive (block until data available)
fmt.Println(value) // 42
```

### Buffered Channel

```go
ch := make(chan string, 3) // Capacity 3

ch <- "hello" // Non-blocking (buffer not full)
ch <- "world"
ch <- "!"

// ch <- "overflow" // Deadlock! Buffer full
```

## Send နှင့် Receive

```go
ch := make(chan int)

// Send (write-only)
ch <- 42

// Receive (read-only)
value := <-ch

// Channel direction in function signature
func producer(ch chan<- int) { // Send-only
    ch <- 42
}

func consumer(ch <-chan int) { // Receive-only
    val := <-ch
    fmt.Println(val)
}
```

## Close Channel

```go
ch := make(chan int, 5)

// Send data
for i := 0; i < 5; i++ {
    ch <- i
}
close(ch) // Close channel

// Receive with range (until closed)
for val := range ch {
    fmt.Println(val)
}

// Check if channel is closed
val, ok := <-ch
if !ok {
    fmt.Println("Channel closed")
}
```

## Select

Multiple channels ကို စောင့်ကြည့်ခြင်း:

```go
ch1 := make(chan string)
ch2 := make(chan string)

go func() {
    time.Sleep(1 * time.Second)
    ch1 <- "one"
}()

go func() {
    time.Sleep(2 * time.Second)
    ch2 <- "two"
}()

select {
case msg := <-ch1:
    fmt.Println("Received:", msg)
case msg := <-ch2:
    fmt.Println("Received:", msg)
case <-time.After(3 * time.Second):
    fmt.Println("Timeout!")
}
```

### Non-blocking Select

```go
select {
case msg := <-ch:
    fmt.Println("Received:", msg)
default:
    fmt.Println("No data available")
}
```

## Channel Patterns

### Fan-out, Fan-in

```go
// Fan-out — အလုပ်ကို workers များစွာ ခွဲဝေခြင်း
func fanOut(input <-chan int, workers int) []<-chan int {
    channels := make([]<-chan int, workers)
    for i := 0; i < workers; i++ {
        channels[i] = worker(input)
    }
    return channels
}

// Fan-in — Channels များမှ result များ စုပေါင်းခြင်း
func fanIn(channels ...<-chan int) <-chan int {
    var wg sync.WaitGroup
    merged := make(chan int)

    for _, ch := range channels {
        wg.Add(1)
        go func(c <-chan int) {
            defer wg.Done()
            for val := range c {
                merged <- val
            }
        }(ch)
    }

    go func() {
        wg.Wait()
        close(merged)
    }()

    return merged
}
```

### Pipeline

```go
// Stage 1: Generate numbers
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

// Stage 2: Square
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

// Stage 3: Filter
func filter(in <-chan int, fn func(int) bool) <-chan int {
    out := make(chan int)
    go func() {
        for n := range in {
            if fn(n) {
                out <- n
            }
        }
        close(out)
    }()
    return out
}

// Pipeline
func main() {
    nums := generate(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
    squared := square(nums)
    evens := filter(squared, func(n int) bool { return n%2 == 0 })

    for val := range evens {
        fmt.Println(val) // 4, 16, 36, 64, 100
    }
}
```

### Done Channel (Cancellation)

```go
func worker(done <-chan struct{}, id int) {
    for {
        select {
        case <-done:
            fmt.Printf("Worker %d stopping\n", id)
            return
        default:
            fmt.Printf("Worker %d working\n", id)
            time.Sleep(500 * time.Millisecond)
        }
    }
}

func main() {
    done := make(chan struct{})

    for i := 1; i <= 3; i++ {
        go worker(done, i)
    }

    time.Sleep(2 * time.Second)
    close(done) // Signal all workers to stop
    time.Sleep(time.Second)
}
```

### Semaphore Pattern

```go
func main() {
    sem := make(chan struct{}, 3) // Max 3 concurrent
    var wg sync.WaitGroup

    for i := 0; i < 10; i++ {
        wg.Add(1)
        go func(id int) {
            defer wg.Done()
            sem <- struct{}{} // Acquire
            defer func() { <-sem }() // Release

            fmt.Printf("Task %d running\n", id)
            time.Sleep(time.Second)
        }(i)
    }

    wg.Wait()
}
```

## Channel Best Practices

1. **Sender က close** — Receiver က မပိတ်ရ
2. **Channel direction** — `chan<-` / `<-chan` ဖြင့် restrict
3. **Buffered ကို careful** — Deadlock ဖြစ်နိုင်
4. **Select + default** — Non-blocking operations
5. **Done channel** — Graceful shutdown

## နောက်တစ်ဆင့်

File I/O နှင့် Testing အကြောင်းကို [12 — File I/O နှင့် Testing](./12-io-testing.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** Go Proverb: "Channels orchestrate; mutexes serialize." — Channels ကို ဦးစားပေး သုံးပါ။
