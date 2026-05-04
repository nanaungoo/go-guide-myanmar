# 03 — Go Fundamentals

> **အဆင့်:** 🟢 Beginner
> **ကြာချိန်:** ၁.၅ နာရီ
> **ရည်ရွယ်ချက်:** Go ၏ basic syntax, types, variables, functions ကို နားလည်ရန်

---

## Package နှင့် Import

```go
package main // တိုင်းသော .go file တွင် package declaration ရှိရမည်

import (
    "fmt"       // Standard library
    "math/rand" // Sub-package
)

func main() {
    fmt.Println("Random:", rand.Intn(100))
}
```

## Variables

### Declaration

```go
// var keyword ဖြင့်
var name string = "Go"
var age int = 15

// Type inference
var language = "Go" // string type ကို ခန့်မှန်း

// Short declaration (function body အတွင်းသာ)
version := "1.22"
count := 100

// Multiple declaration
var (
    x int    = 1
    y string = "hello"
    z bool   = true
)

// Multiple short declaration
a, b := 10, 20
```

### Constants

```go
const Pi = 3.14159
const (
    StatusOK    = 200
    StatusError = 500
)
const Greeting = "Hello" // Type မသတ်မှတ်လည်း ရ

// iota — auto-increment
const (
    Sunday = iota // 0
    Monday        // 1
    Tuesday       // 2
    Wednesday     // 3
)
```

## Data Types

### Basic Types

```go
// Boolean
var active bool = true

// Integer
var count int = 42          // Platform-dependent (32 or 64 bit)
var small int8 = 127        // -128 to 127
var big int64 = 9223372036854775807
var unsigned uint = 42      // Unsigned

// Float
var pi float64 = 3.14159
var smallFloat float32 = 3.14

// String
var greeting string = "Hello, Go!"
var raw string = `This is a
raw string literal
with newlines`

// Byte (alias for uint8)
var b byte = 'A'

// Rune (alias for int32, Unicode code point)
var r rune = '你'
```

### Zero Values

Variable ကို declare လုပ်ပြီး value မပေးပါက zero value ကို ရရှိပါသည်:

| Type | Zero Value |
|------|-----------|
| `int` | `0` |
| `float64` | `0.0` |
| `bool` | `false` |
| `string` | `""` |
| `pointer` | `nil` |
| `slice` | `nil` |
| `map` | `nil` |

## Type Conversion

Go တွင် **implicit type conversion မရှိ** — explicit conversion လုပ်ရပါသည်:

```go
var i int = 42
var f float64 = float64(i)
var u uint = uint(f)

// String ↔ Number
s := strconv.Itoa(42)       // "42"
n, err := strconv.Atoi("42") // 42
```

## Functions

### Basic Function

```go
func add(a int, b int) int {
    return a + b
}

// Same type shorthand
func add(a, b int) int {
    return a + b
}
```

### Multiple Return Values

```go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("division by zero")
    }
    return a / b, nil
}

// အသုံးပြုခြင်း
result, err := divide(10, 3)
if err != nil {
    fmt.Println("Error:", err)
    return
}
fmt.Println("Result:", result)
```

### Named Return Values

```go
func split(sum int) (x, y int) {
    x = sum * 4 / 9
    y = sum - x
    return // naked return — named values ကို automatically return
}
```

### Variadic Functions

```go
func sum(numbers ...int) int {
    total := 0
    for _, n := range numbers {
        total += n
    }
    return total
}

fmt.Println(sum(1, 2, 3, 4, 5)) // 15
```

### Functions as Values (Closures)

```go
// Function variable
var operation func(int, int) int
operation = func(a, b int) int {
    return a + b
}

// Closure
func counter() func() int {
    count := 0
    return func() int {
        count++
        return count
    }
}

c := counter()
fmt.Println(c()) // 1
fmt.Println(c()) // 2
```

## Defer

`defer` သည် function ပြီးဆုံးခါနီးမှ run မည့် function call ကို စီစဉ်ပေးပါသည်:

```go
func readFile(filename string) {
    f, err := os.Open(filename)
    if err != nil {
        log.Fatal(err)
    }
    defer f.Close() // Function ပြီးမှ close

    // File ဖတ်ခြင်း...
}
```

### Defer Stack (LIFO)

```go
fmt.Println("start")
defer fmt.Println("first defer")
defer fmt.Println("second defer")
fmt.Println("end")

// Output:
// start
// end
// second defer
// first defer
```

## fmt Package

```go
// Print
fmt.Println("Hello")           // + newline
fmt.Print("Hello")             // No newline
fmt.Printf("Name: %s, Age: %d\n", "Go", 15)

// Format verbs
fmt.Printf("%v\n", value)   // Default format
fmt.Printf("%+v\n", struct) // With field names
fmt.Printf("%#v\n", value)  // Go syntax
fmt.Printf("%T\n", value)   // Type
fmt.Printf("%d\n", 42)      // Integer
fmt.Printf("%f\n", 3.14)    // Float
fmt.Printf("%s\n", "hello") // String
fmt.Printf("%t\n", true)    // Boolean
fmt.Printf("%x\n", 255)     // Hex

// String formatting
s := fmt.Sprintf("Name: %s", "Go")
```

## Type Conversion Rules

```go
// ✅ Explicit — OK
var i int = 42
var f float64 = float64(i)

// ❌ Implicit — Error
var i int = 42
var f float64 = i // Compile error!

// ✅ Interface assertion
var i interface{} = "hello"
s := i.(string) // Type assertion
```

## နောက်တစ်ဆင့်

Control structures အကြောင်းကို [04 — Control Structures](./04-control-structures.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** `go fmt` ကို run ပါ — Go တွင် formatting debate မရှိပါ။
