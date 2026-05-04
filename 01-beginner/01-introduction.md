# 01 — Go မိတ်ဆက် (Introduction to Go)

> **အဆင့်:** 🟢 Beginner
> **ကြာချိန်:** ၃၀ မိနစ်
> **ရည်ရွယ်ချက်:** Go ဆိုတာ ဘာလဲ၊ ဘာကြောင့် သုံးသလဲ နားလည်ရန်

---

## Go ဆိုတာ ဘာလဲ?

Go (Golang) သည် Google မှ ဖန်တီးထားသော **open-source programming language** ဖြစ်ပါသည်။ **Simplicity**, **reliability**, and **efficiency** ကို အဓိကထား ဒီဇိုင်းဆွဲထားပါသည်။

### အဓိက အချက်များ

- **Compiled language** — Machine code အဖြစ် compile ဖြစ်ပြီး အလွန် fast
- **Statically typed** — Compile time တွင် type checking
- **Garbage collection** — Memory management အလိုအလျောက်
- **Concurrency built-in** — Goroutines နှင့် channels ပါဝင်
- **Fast compilation** — Large codebase များပါ မြန်မြန် compile
- **Cross-platform** — Linux, macOS, Windows, ARM

## ဘာကြောင့် Go ကို သုံးသလဲ?

### 1. Simplicity

Go သည် deliberately simple ဖြစ်ပါသည်။ Keywords ၂၅ ခုသာ ရှိပြီး syntax ရှင်းလင်းပါသည်။

### 2. Concurrency

Goroutines များဖြင့် concurrent code ကို လွယ်ကူစွာ ရေးနိုင်ပါသည်:

```go
go func() {
    fmt.Println("Running concurrently")
}()
```

### 3. Performance

C/C++ နှင့် ယှဉ်နိုင်သော performance ရှိပြီး Python/JavaScript ကဲ့သို့ ရေးရလွယ်ပါသည်။

### 4. Built-in Tooling

Go တွင် tools အားလုံး ပါဝင်ပါသည်:

| Tool | အသုံးပြုပုံ |
|------|-------------|
| `go build` | Compile |
| `go run` | Compile + Run |
| `go test` | Testing |
| `go fmt` | Formatting |
| `go vet` | Static analysis |
| `go mod` | Dependency management |
| `go doc` | Documentation |

### 5. Scalability

Go သည် large-scale systems များအတွက် ဒီဇိုင်းဆွဲထားပါသည်။ Docker, Kubernetes, Terraform တို့ Go ဖြင့် ရေးထားပါသည်။

## Go သုံးသော Company ကြီးများ

| Company | အသုံးပြုပုံ |
|---------|-------------|
| **Google** | Internal infrastructure |
| **Docker** | Container runtime |
| **Kubernetes** | Container orchestration |
| **Uber** | Microservices |
| **Dropbox** | Performance-critical backend |
| **Cloudflare** | Networking tools |
| **Twitch** | Chat systems |

## Go ၏ Design Philosophy

```
"Less is more."
"Simplicity is the ultimate sophistication."
```

- **No inheritance** — Composition over inheritance
- **No exceptions** — Explicit error handling
- **No generics** (originally) — Now added in Go 1.18
- **No annotations** — Code should speak for itself
- **One way to do things** — Consistency over choice

## Hello, World!

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

### Run ခြင်း

```bash
go run main.go
# Output: Hello, World!
```

### Compile ခြင်း

```bash
go build -o hello main.go
./hello
# Output: Hello, World!
```

## Go vs Other Languages

| Feature | Go | Python | Node.js | Rust |
|---------|-----|--------|---------|------|
| Type System | Static | Dynamic | Dynamic | Static |
| Compilation | Fast | Interpreted | JIT | Slow |
| Concurrency | Goroutines | Threads | Event Loop | async/await |
| Learning Curve | Low | Low | Medium | High |
| Performance | High | Low | Medium | Very High |
| Memory | GC | GC | GC | Ownership |

## နောက်တစ်ဆင့်

Go install လုပ်ပုံကို [02 — Installation နှင့် Setup](./02-installation.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** [A Tour of Go](https://go.dev/tour/) ကို online မှာ စမ်းကြည့်ပါ — interactive tutorial ဖြစ်ပါသည်။
