# 05 — Arrays, Slices, Maps

> **အဆင့်:** 🟢 Beginner
> **ကြာချိန်:** ၁ နာရီ
> **ရည်ရွယ်ချက်:** Go ၏ data structures များကို နားလည်ပြီး အသုံးပြုတတ်ရန်

---

## Arrays

Fixed-size, same-type elements များ ထည့်သွင်းနိုင်သော collection:

```go
// Declaration
var numbers [5]int                    // [0 0 0 0 0] (zero values)
colors := [3]string{"red", "green", "blue"}

// Size inference
primes := [...]int{2, 3, 5, 7, 11}   // Size auto-detected

// Access
fmt.Println(colors[0]) // "red"
colors[1] = "yellow"   // Modify

// Length
fmt.Println(len(colors)) // 3

// Iteration
for i, v := range colors {
    fmt.Printf("Index: %d, Value: %s\n", i, v)
}
```

> ⚠️ Go တွင် array သည် **value type** ဖြစ်ပါသည် — function သို့ ပေးပို့ပါက copy ဖြစ်ပါသည်။

## Slices

Arrays ထက် ပိုပြီး အသုံးများသော **dynamic-length** reference type:

```go
// Creation
var s []int                          // nil slice
s2 := []int{1, 2, 3, 4, 5}         // Literal
s3 := make([]int, 5)                // Length 5, capacity 5
s4 := make([]int, 3, 10)            // Length 3, capacity 10

// Access
fmt.Println(s2[0])    // 1
fmt.Println(s2[2:4])  // [3 4] (sub-slice)

// Length နှင့် Capacity
fmt.Println(len(s2))  // 5 — current length
fmt.Println(cap(s2))  // 5 — max length before realloc
```

### Append

```go
s := []int{1, 2, 3}
s = append(s, 4)           // [1 2 3 4]
s = append(s, 5, 6, 7)     // [1 2 3 4 5 6 7]

// Merge slices
s2 := []int{8, 9, 10}
s = append(s, s2...)        // Spread operator
```

### Copy

```go
src := []int{1, 2, 3, 4, 5}
dst := make([]int, len(src))
copy(dst, src)

// Partial copy
dst2 := make([]int, 3)
copy(dst2, src[1:4]) // [2 3 4]
```

### Delete

```go
s := []int{1, 2, 3, 4, 5}

// Delete index 2
s = append(s[:2], s[3:]...) // [1 2 4 5]
```

### Nil vs Empty

```go
var nilSlice []int           // nil — len=0, cap=0
emptySlice := []int{}        // empty — len=0, cap=0
makeSlice := make([]int, 0)  // empty — len=0, cap=0

// Both work with append
nilSlice = append(nilSlice, 1)     // OK
emptySlice = append(emptySlice, 1) // OK
```

## Maps

Key-value pairs များ သိမ်းဆည်းသော hash table:

```go
// Creation
var m map[string]int                        // nil map
scores := map[string]int{                   // Literal
    "math":    90,
    "english": 85,
    "science": 95,
}
m2 := make(map[string]int)                  // Empty map

// Access
fmt.Println(scores["math"])    // 90
fmt.Println(scores["unknown"]) // 0 (zero value)

// Check existence
val, ok := scores["math"]
if ok {
    fmt.Println("Found:", val)
}

// Short form
if val, ok := scores["math"]; ok {
    fmt.Println("Found:", val)
}

// Set/Update
scores["history"] = 88        // Add new
scores["math"] = 95           // Update

// Delete
delete(scores, "english")

// Length
fmt.Println(len(scores))
```

### Map Iteration

```go
for key, value := range scores {
    fmt.Printf("%s: %d\n", key, value)
}

// Keys only
for key := range scores {
    fmt.Println(key)
}
```

> ⚠️ Map iteration order သည် **random** ဖြစ်ပါသည် — order လိုပါက sort လုပ်ပါ။

## Slice of Maps

```go
users := []map[string]string{
    {"name": "Aung", "age": "25"},
    {"name": "Mg", "age": "30"},
}

for _, user := range users {
    fmt.Println(user["name"])
}
```

## Slices နှင့် Reference Behavior

```go
original := []int{1, 2, 3, 4, 5}
sub := original[1:3] // [2 3]

// Sub-slice ပြောင်းလိုက်ပါက original ပါ ပြောင်းသွားပါသည်!
sub[0] = 99
fmt.Println(original) // [1 99 3 4 5]

// ကာကွယ်ရန် copy သုံးပါ
safe := make([]int, len(original[1:3]))
copy(safe, original[1:3])
```

## နောက်တစ်ဆင့်

Packages နှင့် Modules အကြောင်းကို [06 — Packages နှင့် Modules](./06-packages.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** Production code တွင် `make([]T, 0)` ကို သုံးပါ — nil slice ထက် intention ပိုရှင်းပါသည်။
