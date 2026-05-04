# 13 — Generics

> **အဆင့်:** 🔴 Advanced
> **ကြာချိန်:** ၁ နာရီ
> **ရည်ရွယ်ချက်:** Go 1.18+ generics ကို နားလည်ပြီး type-safe reusable code ရေးတတ်ရန်

---

## Generics ဆိုတာ ဘာလဲ?

Generics ဖြင့် **type parameters** ပါသော functions/types များ ရေးနိုင်ပါသည်။ Multiple types ဖြင့် အလုပ်လုပ်နိုင်ပြီး type safety ရှိပါသည်။

## Generic Functions

### မတိုင်မီ (Without Generics)

```go
func SumInts(numbers []int) int {
    total := 0
    for _, n := range numbers {
        total += n
    }
    return total
}

func SumFloats(numbers []float64) float64 {
    total := 0.0
    for _, n := range numbers {
        total += n
    }
    return total
}
```

### Generics ဖြင့်

```go
// Type constraint
type Number interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
    ~float32 | ~float64
}

// Generic function
func Sum[T Number](numbers []T) T {
    var total T
    for _, n := range numbers {
        total += n
    }
    return total
}

// အသုံးပြုခြင်း
intSum := Sum([]int{1, 2, 3, 4, 5})         // 15
floatSum := Sum([]float64{1.5, 2.5, 3.0})   // 7.0
```

## Type Constraints

### Any

```go
func Print[T any](value T) {
    fmt.Println(value)
}
```

### Comparable

```go
func Contains[T comparable](slice []T, target T) bool {
    for _, v := range slice {
        if v == target {
            return true
        }
    }
    return false
}
```

### Custom Constraints

```go
// Union constraint
type Signed interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64
}

type Unsigned interface {
    ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64
}

type Integer interface {
    Signed | Unsigned
}

// Method constraint
type Stringer interface {
    String() string
}

// Combined constraint
type Ordered interface {
    Integer | ~float32 | ~float64 | ~string
}
```

## Generic Types

```go
// Generic Stack
type Stack[T any] struct {
    items []T
}

func (s *Stack[T]) Push(item T) {
    s.items = append(s.items, item)
}

func (s *Stack[T]) Pop() (T, bool) {
    var zero T
    if len(s.items) == 0 {
        return zero, false
    }
    item := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return item, true
}

func (s *Stack[T]) Len() int {
    return len(s.items)
}

// အသုံးပြုခြင်း
intStack := &Stack[int]{}
intStack.Push(1)
intStack.Push(2)
intStack.Push(3)
val, _ := intStack.Pop() // 3

strStack := &Stack[string]{}
strStack.Push("hello")
strStack.Push("world")
```

## Generic Map/Filter

```go
func Map[T, U any](slice []T, fn func(T) U) []U {
    result := make([]U, len(slice))
    for i, v := range slice {
        result[i] = fn(v)
    }
    return result
}

func Filter[T any](slice []T, fn func(T) bool) []T {
    var result []T
    for _, v := range slice {
        if fn(v) {
            result = append(result, v)
        }
    }
    return result
}

func Reduce[T, U any](slice []T, initial U, fn func(U, T) U) U {
    result := initial
    for _, v := range slice {
        result = fn(result, v)
    }
    return result
}

// အသုံးပြုခြင်း
numbers := []int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}

doubled := Map(numbers, func(n int) int { return n * 2 })
// [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]

evens := Filter(numbers, func(n int) bool { return n%2 == 0 })
// [2, 4, 6, 8, 10]

sum := Reduce(numbers, 0, func(acc, n int) int { return acc + n })
// 55
```

## Generic Map (Data Structure)

```go
type Map[K comparable, V any] struct {
    data map[K]V
}

func NewMap[K comparable, V any]() *Map[K, V] {
    return &Map[K, V]{data: make(map[K]V)}
}

func (m *Map[K, V]) Set(key K, value V) {
    m.data[key] = value
}

func (m *Map[K, V]) Get(key K) (V, bool) {
    val, ok := m.data[key]
    return val, ok
}

func (m *Map[K, V]) Delete(key K) {
    delete(m.data, key)
}

func (m *Map[K, V]) Len() int {
    return len(m.data)
}
```

## Type Inference

```go
// Type inference — explicit type argument မလို
result := Sum([]int{1, 2, 3})           // T = int (inferred)
result := Sum([]float64{1.5, 2.5})      // T = float64 (inferred)

// Sometimes needed
var numbers []int = []int{1, 2, 3}
result := Sum[int](numbers)              // Explicit
```

## Constraints with ~ (Underlying Type)

```go
type MyInt int

type Number interface {
    ~int | ~float64
}

func Add[T Number](a, b T) T {
    return a + b
}

var x MyInt = 10
var y MyInt = 20
result := Add(x, y) // ✅ Works — MyInt's underlying type is int
```

## နောက်တစ်ဆင့်

Database access အကြောင်းကို [14 — Database Access](./14-database.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** Generics ကို over-engineer မလုပ်ပါနှင့် — concrete types ဖြင့် ရေးလို့ရရင် ရေးပါ။
