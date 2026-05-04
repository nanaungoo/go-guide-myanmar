# 18 — Deployment နှင့် Best Practices

> **အဆင့်:** 🔴 Advanced
> **ကြာချိန်:** ၁.၅ နာရီ
> **ရည်ရွယ်ချက်:** Go application ကို production-ready ဖြစ်အောင် deploy လုပ်တတ်ရန်

---

## Environment Variables

```go
import "os"

func getConfig() Config {
    return Config{
        Port:     getEnv("PORT", "8080"),
        DBURL:    getEnv("DATABASE_URL", "postgres://localhost/mydb"),
        JWTSecret: os.Getenv("JWT_SECRET"),
        IsProd:   os.Getenv("ENV") == "production",
    }
}

func getEnv(key, fallback string) string {
    if val := os.Getenv(key); val != "" {
        return val
    }
    return fallback
}
```

## Graceful Shutdown

```go
func main() {
    srv := &http.Server{
        Addr:    ":8080",
        Handler: router,
    }

    go func() {
        if err := srv.ListenAndServe(); err != http.ErrServerClosed {
            log.Fatal(err)
        }
    }()

    // Wait for interrupt signal
    quit := make(chan os.Signal, 1)
    signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
    <-quit

    log.Println("Shutting down...")

    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()

    if err := srv.Shutdown(ctx); err != nil {
        log.Fatal(err)
    }

    log.Println("Server stopped")
}
```

## Docker

### Multi-stage Dockerfile

```dockerfile
# Build
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /app/server ./cmd/server

# Production
FROM alpine:3.19
RUN apk --no-cache add ca-certificates
COPY --from=builder /app/server /server
EXPOSE 8080
ENV ENV=production
CMD ["/server"]
```

### .dockerignore

```
.git
*.md
tmp/
vendor/
```

### Docker Compose

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - DATABASE_URL=postgres://postgres:pass@db:5432/mydb?sslmode=disable
      - JWT_SECRET=secret
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  pgdata:
```

## CI/CD — GitHub Actions

```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.22'
      - run: go test -race -cover ./...
      - run: go build ./...

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build & Push Docker
        run: |
          docker build -t myapp:${{ github.sha }} .
          # Push to registry...
```

## Health Check

```go
func healthHandler(db *pgxpool.Pool) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()
        status := map[string]string{"status": "ok"}

        if err := db.Ping(ctx); err != nil {
            status["database"] = "down"
            status["status"] = "degraded"
            w.WriteHeader(http.StatusServiceUnavailable)
        }

        json.NewEncoder(w).Encode(status)
    }
}
```

## Structured Logging

```go
import "log/slog"

func main() {
    logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
        Level: slog.LevelInfo,
    }))
    slog.SetDefault(logger)

    slog.Info("server starting",
        "port", 8080,
        "env", "production",
    )

    slog.Error("database connection failed",
        "error", err,
        "dsn", dsn,
    )
}
```

## Idiomatic Go — Best Practices

### Error Handling

```go
// ✅ Wrap errors with context
if err != nil {
    return fmt.Errorf("fetching user %d: %w", id, err)
}

// ✅ Check errors immediately
f, err := os.Open(path)
if err != nil {
    return err
}
defer f.Close()
```

### Naming

```go
// ✅ Short, clear names
func (s *Server) handleUser(w http.ResponseWriter, r *http.Request)

// ✅ Interface names — -er suffix
type Reader interface { Read(p []byte) (n int, err error) }
type Writer interface { Write(p []byte) (n int, err error) }

// ✅ Package names — lowercase, single word
package user
package http
```

### Project Layout

```
myproject/
├── cmd/
│   └── server/
│       └── main.go        ← Entry point
├── internal/              ← Private packages
│   ├── handler/
│   ├── service/
│   ├── repository/
│   └── model/
├── pkg/                   ← Public packages
│   └── auth/
├── api/                   ← API specs
│   └── openapi.yaml
├── migrations/            ← DB migrations
├── go.mod
├── go.sum
├── Dockerfile
├── Makefile
└── README.md
```

### Makefile

```makefile
.PHONY: build test run clean

build:
	go build -ldflags="-s -w" -o bin/server ./cmd/server

test:
	go test -race -cover ./...

run:
	go run ./cmd/server

clean:
	rm -rf bin/

lint:
	golangci-lint run ./...

docker:
	docker build -t myapp .
```

## Go Proverbs (အကျဉ်းချုပ်)

> 1. **Don't communicate by sharing memory; share memory by communicating.**
> 2. **Concurrency is not parallelism.**
> 3. **The bigger the interface, the weaker the abstraction.**
> 4. **Make the zero value useful.**
> 5. **`interface{}` says nothing.**
> 6. **A little copying is better than a little dependency.**
> 7. **Errors are values.**
> 8. **Don't just check errors, handle them gracefully.**
> 9. **Clear is better than clever.**
> 10. **Reflection is never clear.**

---

> 🎉 **ဂုဏ်ယူပါတယ်!** Go Learning Path တစ်ခုလုံး ပြီးဆုံးပါပြီ!
>
> **ဆက်လက် လေ့လူရန်:**
> - [Go Official Docs](https://go.dev/doc/)
> - [Effective Go](https://go.dev/doc/effective_go)
> - [Go by Example](https://gobyexample.com/)
> - [Go Standard Library](https://pkg.go.dev/std)
> - [Go Proverbs](https://go-proverbs.github.io/)
