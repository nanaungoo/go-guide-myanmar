# 06 — Packages နှင့် Modules

> **အဆင့်:** 🟢 Beginner
> **ကြာချိန်:** ၄၅ မိနစ်
> **ရည်ရွယ်ချက်:** Go module system, package structure, dependency management ကို နားလည်ရန်

---

## Package ဆိုတာ ဘာလဲ?

Go တွင် code ကို **packages** များဖြင့် organize လုပ်ပါသည်။ Directory တစ်ခုထဲရှိ `.go` files အားလုံးသည် package တစ်ခုတည်း ဖြစ်ပါသည်။

### Rules

- Directory တစ်ခုတွင် package တစ်ခုတည်းသာ ရှိရမည်
- `package main` — executable program (entry point)
- Other packages — library code

## Module ဆိုတာ ဘာလဲ?

Module သည် packages များစုပေါင်းထားသော unit ဖြစ်ပြီး `go.mod` ဖိုင်ဖြင့် သတ်မှတ်ပါသည်။

### Module Initialize

```bash
mkdir myproject
cd myproject
go mod init github.com/username/myproject
```

### go.mod

```
module github.com/username/myproject

go 1.22

require (
    github.com/gin-gonic/gin v1.9.1
)
```

## Project Structure

```
myproject/
├── go.mod
├── go.sum
├── main.go              ← package main (entry point)
├── cmd/
│   └── server/
│       └── main.go
├── internal/            ← Private packages
│   ├── handler/
│   │   └── handler.go
│   ├── model/
│   │   └── user.go
│   └── service/
│       └── user.go
├── pkg/                 ← Public packages
│   └── utils/
│       └── helper.go
└── api/
    └── spec.go
```

## Export Rules

Go တွင် visibility ကို **capitalization** ဖြင့် သတ်မှတ်ပါသည်:

```go
package math

// Exported (public) — Capital letter
func Add(a, b int) int { return a + b }

// Unexported (private) — lowercase
func add(a, b int) int { return a + b }
```

| Name | Visibility |
|------|-----------|
| `Add` | Exported (any package can use) |
| `add` | Unexported (same package only) |

## Import

```go
import (
    "fmt"                              // Standard library
    "github.com/gin-gonic/gin"         // Third-party
    "github.com/user/myproject/utils"  // Local
)

// Alias
import (
    myfmt "fmt"
    . "math" // Dot import (avoid!)
)
```

### Import Groups

```go
import (
    // Standard library
    "fmt"
    "os"

    // Third-party
    "github.com/gin-gonic/gin"

    // Local
    "github.com/user/myproject/utils"
)
```

## Package Naming

```go
// ✅ Good — short, lowercase, no underscores
package user
package http
package json

// ❌ Bad
package user_service   // underscore
package UserService    // MixedCaps
package myUserPackage  // too long
```

## Init Function

```go
// တိုင်းသော package တွင် init() function ကို 0 or more ထားနိုင်ပါသည်
// Program start မှာ main() မတိုင်မီ automatically run

func init() {
    fmt.Println("Package initialized")
}

// Multiple init functions (run in order)
func init() { fmt.Println("First init") }
func init() { fmt.Println("Second init") }
```

## Dependency Management

```bash
# Add dependency
go get github.com/gin-gonic/gin

# Update dependency
go get -u github.com/gin-gonic/gin

# Tidy (remove unused, add missing)
go mod tidy

# Download all dependencies
go mod download

# Show dependency graph
go mod graph

# Verify dependencies
go mod verify

# Vendor dependencies
go mod vendor
```

## Internal Packages

`internal/` directory ထဲရှိ packages များကို parent directory အပြင်ဘက်မှ import မလုပ်နိုင်ပါ:

```
myproject/
├── internal/
│   └── secret/      ← myproject code မှသာ import ရ
└── cmd/
    └── app/
        └── main.go  ← Can import internal/secret
```

## Standard Library အရေးကြီး Packages

| Package | အသုံးပြုပုံ |
|---------|-------------|
| `fmt` | Formatting I/O |
| `os` | OS interface |
| `io` | I/O primitives |
| `net/http` | HTTP client/server |
| `encoding/json` | JSON encoding |
| `strconv` | String conversion |
| `strings` | String manipulation |
| `math` | Math functions |
| `time` | Time operations |
| `sync` | Synchronization |
| `context` | Context propagation |
| `testing` | Testing framework |
| `log` | Logging |
| `errors` | Error handling |

## နောက်တစ်ဆင့်

Structs နှင့် Methods အကြောင်းကို [07 — Structs နှင့် Methods](../02-intermediate/07-structs.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** `internal/` convention ကို သုံးပါ — package visibility ကို code-level မှာ control လုပ်နိုင်ပါသည်။
