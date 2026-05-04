# 04 — Control Structures

> **အဆင့်:** 🟢 Beginner
> **ကြာချိန်:** ၁ နာရီ
> **ရည်ရွယ်ချက်:** if, for, switch, select ကို တတ်မြောက်ရန်

---

## If

Go တွင် `if` တွင် parentheses မလိုပါ၊ braces ကိုတော့ မဖြစ်မနေ သုံးရပါသည်:

```go
if x > 0 {
    fmt.Println("Positive")
}

// If with initialization
if err := doSomething(); err != nil {
    fmt.Println("Error:", err)
}

// If-else
if x > 0 {
    fmt.Println("Positive")
} else if x < 0 {
    fmt.Println("Negative")
} else {
    fmt.Println("Zero")
}
```

> ⚠️ Go တွင် opening brace `{` ကို next line တွင် မထားရ — same line တွင် ထားရပါသည်။

## For

Go တွင် loop အမျိုးအစားတစ်ခုတည်းသာ ရှိပါသည် — `for`:

### Standard For

```go
// C-style for
for i := 0; i < 10; i++ {
    fmt.Println(i)
}

// While-style
count := 0
for count < 10 {
    count++
}

// Infinite loop
for {
    // break ဖြင့် ရပ်
    break
}
```

### Range

```go
// Slice/Array
for i, v := range []int{10, 20, 30} {
    fmt.Printf("Index: %d, Value: %d\n", i, v)
}

// String
for i, ch := range "Hello, Go!" {
    fmt.Printf("Index: %d, Char: %c\n", i, ch)
}

// Map
for key, value := range map[string]int{"a": 1, "b": 2} {
    fmt.Printf("Key: %s, Value: %d\n", key, value)
}

// Channel
for v := range ch {
    fmt.Println(v)
}

// Index only
for i := range slice {
    fmt.Println(i)
}

// Value only (blank identifier)
for _, v := range slice {
    fmt.Println(v)
}
```

## Switch

Go ၏ `switch` သည် C/Java ထက် ပိုပြီး flexible ဖြစ်ပါသည်:

### Basic Switch

```go
switch day {
case "Monday":
    fmt.Println("Start of week")
case "Friday":
    fmt.Println("TGIF!")
case "Saturday", "Sunday": // Multiple values
    fmt.Println("Weekend!")
default:
    fmt.Println("Regular day")
}
```

### Switch with Initialization

```switch os := runtime.GOOS; os {
case "darwin":
    fmt.Println("macOS")
case "linux":
    fmt.Println("Linux")
default:
    fmt.Println(os)
}
```

### Type Switch

```go
func checkType(x interface{}) {
    switch v := x.(type) {
    case int:
        fmt.Printf("Integer: %d\n", v)
    case string:
        fmt.Printf("String: %s\n", v)
    case bool:
        fmt.Printf("Boolean: %t\n", v)
    default:
        fmt.Printf("Unknown type: %T\n", v)
    }
}
```

### Tagless Switch (If-else chain replacement)

```go
t := time.Now()
switch {
case t.Hour() < 12:
    fmt.Println("Morning!")
case t.Hour() < 17:
    fmt.Println("Afternoon!")
default:
    fmt.Println("Evening!")
}
```

### Fallthrough

Go တွင် `switch` case များကို automatically break ပါသည်။ `fallthrough` keyword ဖြင့် နောက် case ကို ဆက် run နိုင်ပါသည်:

```go
switch n {
case 1:
    fmt.Println("One")
    fallthrough
case 2:
    fmt.Println("Also reached when n=1")
}
```

## Select (Channels)

Goroutines များကြား communication အတွက်:

```go
select {
case msg := <-ch1:
    fmt.Println("From ch1:", msg)
case msg := <-ch2:
    fmt.Println("From ch2:", msg)
case <-time.After(5 * time.Second):
    fmt.Println("Timeout!")
default:
    fmt.Println("No channel ready")
}
```

## Break နှင့် Continue

```go
// Labeled break
outer:
for i := 0; i < 10; i++ {
    for j := 0; j < 10; j++ {
        if j == 5 {
            break outer // Outer loop ကို break
        }
    }
}

// Labeled continue
outer:
for i := 0; i < 10; i++ {
    for j := 0; j < 10; j++ {
        if j == 5 {
            continue outer // Outer loop next iteration
        }
    }
}
```

## Goto (ရှားပါး)

```go
func main() {
    i := 0
loop:
    if i < 5 {
        fmt.Println(i)
        i++
        goto loop
    }
}
```

> ⚠️ `goto` ကို ရှောင်ပါ — readability ကို ထိခိုက်ပါသည်။

## နောက်တစ်ဆင့်

Collections (Arrays, Slices, Maps) အကြောင်းကို [05 — Arrays, Slices, Maps](./05-collections.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** Go တွင် `while` loop မရှိ — `for condition {}` ကို သုံးပါ။
