# 08 — Interfaces

> **အဆင့်:** 🟡 Intermediate
> **ကြာချိန်:** ၁ နာရီ
> **ရည်ရွယ်ချက်:** Go interfaces ကို နားလည်ပြီး polymorphism အသုံးချတတ်ရန်

---

## Interface ဆိုတာ ဘာလဲ?

Interface သည် **method signatures** များ စုပေါင်းထားသော type ဖြစ်ပါသည်။ Struct တစ်ခုက interface ရှိ methods အားလုံးကို implement လုပ်ပါက ထို struct သည် ထို interface ကို satisfy လုပ်ပါသည်။

### Definition

```go
type Shape interface {
    Area() float64
    Perimeter() float64
}
```

### Implementation (Implicit)

Go တွင် `implements` keyword မရှိ — **implicit satisfaction**:

```go
type Rectangle struct {
    Width, Height float64
}

func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

func (r Rectangle) Perimeter() float64 {
    return 2 * (r.Width + r.Height)
}

// Rectangle သည် Shape interface ကို automatically implement လုပ်ပါသည်
```

### အသုံးပြုခြင်း

```go
func printShapeInfo(s Shape) {
    fmt.Printf("Area: %.2f\n", s.Area())
    fmt.Printf("Perimeter: %.2f\n", s.Perimeter())
}

r := Rectangle{Width: 10, Height: 5}
printShapeInfo(r) // ✅ Works — Rectangle implements Shape
```

## Multiple Interface Implementation

```go
type Circle struct {
    Radius float64
}

func (c Circle) Area() float64 {
    return math.Pi * c.Radius * c.Radius
}

func (c Circle) Perimeter() float64 {
    return 2 * math.Pi * c.Radius
}

// Circle သည် Shape ကို implement လုပ်ပါသည်
// အခြား interface ကိုလည်း implement လုပ်နိုင်ပါသည်
type Describer interface {
    Describe() string
}

func (c Circle) Describe() string {
    return fmt.Sprintf("Circle with radius %.2f", c.Radius)
}
```

## Empty Interface

```go
// interface{} သည် any type ကို ကိုင်တွယ်နိုင်ပါသည်
func describe(i interface{}) {
    fmt.Printf("(%v, %T)\n", i, i)
}

describe(42)       // (42, int)
describe("hello")  // (hello, string)
describe(true)     // (true, bool)

// Go 1.18+ တွင် any alias ရှိပါသည်
func describe(i any) {
    fmt.Printf("(%v, %T)\n", i, i)
}
```

## Type Assertion

Interface value ကို concrete type သို့ ပြောင်းခြင်း:

```go
var i interface{} = "hello"

// Type assertion
s := i.(string)
fmt.Println(s) // "hello"

// Safe assertion (comma ok)
s, ok := i.(string)
if ok {
    fmt.Println(s) // "hello"
}

// Type switch
switch v := i.(type) {
case int:
    fmt.Printf("Integer: %d\n", v)
case string:
    fmt.Printf("String: %s\n", v)
case bool:
    fmt.Printf("Boolean: %t\n", v)
default:
    fmt.Printf("Unknown: %T\n", v)
}
```

## Common Interfaces (Standard Library)

### fmt.Stringer

```go
type Stringer interface {
    String() string
}

func (u User) String() string {
    return fmt.Sprintf("%s <%s>", u.Name, u.Email)
}

// fmt.Println ကိုယ်တိုင် Stringer ကို check ပါသည်
fmt.Println(u) // "Aung <aung@example.com>"
```

### error

```go
type error interface {
    Error() string
}

func (e ValidationError) Error() string {
    return fmt.Sprintf("validation failed: %s", e.Field)
}
```

### io.Reader / io.Writer

```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Writer interface {
    Write(p []byte) (n int, err error)
}
```

### sort.Interface

```go
type Interface interface {
    Len() int
    Less(i, j int) bool
    Swap(i, j int)
}
```

## Interface Composition

```go
// Interfaces ကို ပေါင်းစည်းခြင်း
type ReadWriter interface {
    Reader
    Writer
}

type ReadWriteCloser interface {
    Reader
    Writer
    Closer
}
```

## Practical ဥပမာ — Payment System

```go
type PaymentProcessor interface {
    Charge(amount float64) error
    Refund(transactionID string, amount float64) error
}

type StripeProcessor struct {
    apiKey string
}

func (s *StripeProcessor) Charge(amount float64) error {
    fmt.Printf("Stripe: Charging $%.2f\n", amount)
    return nil
}

func (s *StripeProcessor) Refund(id string, amount float64) error {
    fmt.Printf("Stripe: Refunding $%.2f for %s\n", amount, id)
    return nil
}

type PayPalProcessor struct {
    clientID string
}

func (p *PayPalProcessor) Charge(amount float64) error {
    fmt.Printf("PayPal: Charging $%.2f\n", amount)
    return nil
}

func (p *PayPalProcessor) Refund(id string, amount float64) error {
    fmt.Printf("PayPal: Refunding $%.2f for %s\n", amount, id)
    return nil
}

// Dependency injection
type OrderService struct {
    payment PaymentProcessor
}

func (o *OrderService) ProcessOrder(amount float64) error {
    return o.payment.Charge(amount)
}

// အသုံးပြုခြင်း
stripe := &StripeProcessor{apiKey: "sk_..."}
service := &OrderService{payment: stripe}
service.ProcessOrder(99.99)
```

## Interface Best Practices

1. **Small interfaces** — 1-3 methods သာ ထားပါ
2. **Accept interfaces, return structs** — Consumer က interface, producer က struct
3. **Implicit satisfaction** — ကြိုတင် declare မလုပ်ရ
4. **Don't over-abstract** — Interface လိုမှ ဖန်တီးပါ

## နောက်တစ်ဆင့်

Error handling အကြောင်းကို [09 — Error Handling](./09-errors.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** Go Proverb: "The bigger the interface, the weaker the abstraction." — Interface ကို သေးသေးဖြင့် စတင်ပါ။
