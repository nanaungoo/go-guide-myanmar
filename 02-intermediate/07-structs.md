# 07 — Structs နှင့် Methods

> **အဆင့်:** 🟡 Intermediate
> **ကြာချိန်:** ၁ နာရီ
> **ရည်ရွယ်ချက်:** Custom types, structs, method receivers ကို နားလည်ပြီး အသုံးပြုတတ်ရန်

---

## Structs

Go တွင် class မရှိ — **struct** ကို အသုံးပြုပါသည်။ Struct သည် fields များ စုပေါင်းထားသော custom type ဖြစ်ပါသည်။

### Definition

```go
type User struct {
    Name  string
    Email string
    Age   int
}
```

### Creation

```go
// Field names ဖြင့်
u1 := User{
    Name:  "Aung",
    Email: "aung@example.com",
    Age:   25,
}

// Positional (order matters)
u2 := User{"Mg", "mg@example.com", 30}

// Zero value struct
var u3 User // Name: "", Email: "", Age: 0

// Field access
fmt.Println(u1.Name)   // "Aung"
u1.Age = 26            // Modify
```

### Struct Pointer

```go
p := &User{Name: "Aung", Email: "aung@example.com"}
fmt.Println(p.Name)    // Go ကိုယ်တိုင် (*p).Name ကို access
p.Age = 25             // Direct access
```

### Anonymous Structs

```go
point := struct {
    X, Y int
}{10, 20}
```

### Embedded Structs (Composition)

Go တွင် inheritance မရှိ — **embedding** ကို သုံးပါသည်:

```go
type Address struct {
    Street  string
    City    string
    Country string
}

type Employee struct {
    Name    string
    Email   string
    Address        // Embedded (not a field name)
    Salary  int
}

e := Employee{
    Name:  "Aung",
    Email: "aung@company.com",
    Address: Address{
        Street:  "123 Main St",
        City:    "Yangon",
        Country: "Myanmar",
    },
    Salary: 50000,
}

// Embedded fields — direct access
fmt.Println(e.City)    // "Yangon" (e.Address.City ရေးစရာ မလို)
fmt.Println(e.Address.City) // Also valid
```

## Methods

Go တွင် methods များကို **receiver** ဖြင့် struct သို့ ချိတ်ဆက်ပါသည်:

### Value Receiver

```go
func (u User) Greet() string {
    return fmt.Sprintf("Hello, I'm %s", u.Name)
}

// အသုံးပြုခြင်း
u := User{Name: "Aung"}
fmt.Println(u.Greet()) // "Hello, I'm Aung"
```

### Pointer Receiver

```go
func (u *User) SetName(name string) {
    u.Name = name // Original struct ကို ပြောင်းပါသည်
}

func (u *User) SetAge(age int) {
    u.Age = age
}
```

### Value vs Pointer Receiver

| Receiver | အသုံးပြုပုံ |
|----------|-------------|
| `(u User)` | Read-only, no modification |
| `(u *User)` | Modify struct, avoid copy |

> **စည်းမျဉ်း:** Struct ကို modify လုပ်လိုပါက pointer receiver သုံးပါ။ Type ၏ methods အားလုံးကို receiver type တစ်ခုတည်းဖြင့် ညီညွတ်အောင် ရေးပါ။

## Constructor Pattern

Go တွင် constructor keyword မရှိ — convention အရ `New` prefix သုံးပါသည်:

```go
func NewUser(name, email string, age int) *User {
    return &User{
        Name:  name,
        Email: email,
        Age:   age,
    }
}

// With validation
func NewUser(name, email string, age int) (*User, error) {
    if name == "" {
        return nil, fmt.Errorf("name is required")
    }
    if age < 0 {
        return nil, fmt.Errorf("age cannot be negative")
    }
    return &User{Name: name, Email: email, Age: age}, nil
}
```

## Tag

Struct fields တွင် metadata tags ထည့်နိုင်ပါသည်:

```go
type User struct {
    ID    int    `json:"id" db:"id"`
    Name  string `json:"name" db:"name" validate:"required"`
    Email string `json:"email" db:"email" validate:"email"`
    Age   int    `json:"age,omitempty" db:"age"`
}
```

### JSON Marshaling

```go
import "encoding/json"

u := User{ID: 1, Name: "Aung", Email: "aung@example.com", Age: 25}

// Struct → JSON
data, err := json.Marshal(u)
// {"id":1,"name":"Aung","email":"aung@example.com","age":25}

// JSON → Struct
var u2 User
err = json.Unmarshal(data, &u2)
```

## Struct Methods Summary

```go
type Rectangle struct {
    Width, Height float64
}

// Area — value receiver
func (r Rectangle) Area() float64 {
    return r.Width * r.Height
}

// Scale — pointer receiver (modifies)
func (r *Rectangle) Scale(factor float64) {
    r.Width *= factor
    r.Height *= factor
}

// String — implement fmt.Stringer interface
func (r Rectangle) String() string {
    return fmt.Sprintf("%.1fx%.1f", r.Width, r.Height)
}
```

## နောက်တစ်ဆင့်

Interfaces အကြောင်းကို [08 — Interfaces](./08-interfaces.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** Methods အားလုံးကို pointer receiver ဖြင့် ရေးပါ — consistency ရှိပြီး performance ပိုကောင်းပါသည်။
