# 15 — HTTP နှင့် Web Services

> **အဆင့်:** 🔴 Advanced
> **ကြာချိန်:** ၂ နာရီ
> **ရည်ရွယ်ချက်:** Go ဖြင့် HTTP servers, REST APIs, Gin framework တည်ဆောက်တတ်ရန်

---

## net/http (Standard Library)

Go တွင် HTTP server/client built-in ပါဝင်ပါသည်:

### Basic HTTP Server

```go
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(w, "Hello, %s!", r.URL.Path[1:])
    })

    http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Content-Type", "application/json")
        fmt.Fprint(w, `{"status": "ok"}`)
    })

    fmt.Println("Server starting on :8080")
    log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### Routing (Standard Library)

```go
mux := http.NewServeMux()

mux.HandleFunc("GET /api/users", listUsers)
mux.HandleFunc("POST /api/users", createUser)
mux.HandleFunc("GET /api/users/{id}", getUser)
mux.HandleFunc("PUT /api/users/{id}", updateUser)
mux.HandleFunc("DELETE /api/users/{id}", deleteUser)
```

### JSON API

```go
type User struct {
    ID    int    `json:"id"`
    Name  string `json:"name"`
    Email string `json:"email"`
}

func writeJSON(w http.ResponseWriter, status int, data any) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(data)
}

func readJSON(r *http.Request, dst any) error {
    return json.NewDecoder(r.Body).Decode(dst)
}

func listUsers(w http.ResponseWriter, r *http.Request) {
    users := []User{
        {ID: 1, Name: "Aung", Email: "aung@test.com"},
    }
    writeJSON(w, http.StatusOK, users)
}

func createUser(w http.ResponseWriter, r *http.Request) {
    var user User
    if err := readJSON(r, &user); err != nil {
        writeJSON(w, http.StatusBadRequest, map[string]string{"error": err.Error()})
        return
    }
    // Save to DB...
    writeJSON(w, http.StatusCreated, user)
}
```

### Middleware

```go
func loggingMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        log.Printf("%s %s %v", r.Method, r.URL.Path, time.Since(start))
    })
}

func corsMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        w.Header().Set("Access-Control-Allow-Origin", "*")
        w.Header().Set("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE")
        w.Header().Set("Access-Control-Allow-Headers", "Content-Type, Authorization")
        if r.Method == "OPTIONS" {
            w.WriteHeader(http.StatusOK)
            return
        }
        next.ServeHTTP(w, r)
    })
}

// Chain
handler := corsMiddleware(loggingMiddleware(mux))
http.ListenAndServe(":8080", handler)
```

## Gin Framework

```bash
go get github.com/gin-gonic/gin
```

### Basic Gin Server

```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default() // Logger + Recovery middleware

    r.GET("/", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"message": "Hello, Gin!"})
    })

    r.Run(":8080")
}
```

### REST API with Gin

```go
func setupRoutes(r *gin.Engine) {
    api := r.Group("/api")
    {
        users := api.Group("/users")
        {
            users.GET("", listUsers)
            users.POST("", createUser)
            users.GET("/:id", getUser)
            users.PUT("/:id", updateUser)
            users.DELETE("/:id", deleteUser)
        }
    }
}

func listUsers(c *gin.Context) {
    // Query parameters
    page := c.DefaultQuery("page", "1")
    limit := c.DefaultQuery("limit", "10")

    users := getUsersFromDB(page, limit)
    c.JSON(http.StatusOK, gin.H{
        "data":  users,
        "page":  page,
        "limit": limit,
    })
}

func createUser(c *gin.Context) {
    var req struct {
        Name  string `json:"name" binding:"required"`
        Email string `json:"email" binding:"required,email"`
        Age   int    `json:"age" binding:"gte=0,lte=150"`
    }

    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }

    user := User{Name: req.Name, Email: req.Email, Age: req.Age}
    // Save to DB...
    c.JSON(http.StatusCreated, user)
}

func getUser(c *gin.Context) {
    id := c.Param("id")
    // Find user...
    c.JSON(http.StatusOK, gin.H{"id": id, "name": "Aung"})
}
```

### Gin Middleware

```go
// Auth middleware
func authMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        token := c.GetHeader("Authorization")
        if token == "" {
            c.AbortWithStatusJSON(http.StatusUnauthorized,
                gin.H{"error": "No token"})
            return
        }
        // Verify token...
        c.Set("userID", 1)
        c.Next()
    }
}

// Apply
authorized := r.Group("/api", authMiddleware())
{
    authorized.GET("/profile", getProfile)
}
```

### Gin Error Handling

```go
func errorHandler() gin.HandlerFunc {
    return func(c *gin.Context) {
        c.Next()

        if len(c.Errors) > 0 {
            c.JSON(http.StatusInternalServerError, gin.H{
                "errors": c.Errors.Errors(),
            })
        }
    }
}
```

## HTTP Client

```go
// GET request
resp, err := http.Get("https://api.example.com/users")
if err != nil { log.Fatal(err) }
defer resp.Body.Close()

body, _ := io.ReadAll(resp.Body)
fmt.Println(string(body))

// POST request
data := map[string]string{"name": "Aung"}
jsonData, _ := json.Marshal(data)

resp, err := http.Post(
    "https://api.example.com/users",
    "application/json",
    bytes.NewBuffer(jsonData),
)

// Custom client with timeout
client := &http.Client{Timeout: 10 * time.Second}
req, _ := http.NewRequest("GET", "https://api.example.com/users", nil)
req.Header.Set("Authorization", "Bearer token123")
resp, err := client.Do(req)
```

## Best Practices

1. **Standard library ဦးစားပေး** — Simple APIs အတွက်
2. **Gin သုံးပါ** — Complex routing, validation လိုပါက
3. **Middleware** — Logging, auth, CORS
4. **JSON binding** — Request validation
5. **Error responses** — Consistent format
6. **Graceful shutdown** — Server stop ခါနီး connections ပိတ်

## နောက်တစ်ဆင့်

Context အကြောင်းကို [16 — Context နှင့် Cancellation](./16-context.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** net/http ကို အရင် လေ့လာပါ — framework dependencies မလိုဘဲ production-ready API ရေးနိုင်ပါသည်။
