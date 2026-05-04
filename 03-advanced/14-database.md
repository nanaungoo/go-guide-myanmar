# 14 — Database Access

> **အဆင့်:** 🔴 Advanced
> **ကြာချိန်:** ၂ နာရီ
> **ရည်ရွယ်ချက်:** Go ဖြင့် relational databases များ ချိတ်ဆက်အသုံးပြုတတ်ရန်

---

## database/sql Package

Go တွင် built-in `database/sql` package ပါဝင်ပါသည်။ SQL databases အမျိုးမျိုးကို support လုပ်ပါသည်။

### Drivers

| Database | Driver |
|----------|--------|
| PostgreSQL | `github.com/lib/pq`, `github.com/jackc/pgx` |
| MySQL | `github.com/go-sql-driver/mysql` |
| SQLite | `github.com/mattn/go-sqlite3` |
| SQL Server | `github.com/denisenkom/go-mssqldb` |

## PostgreSQL + pgx

```bash
go get github.com/jackc/pgx/v5
```

### Connection

```go
import (
    "context"
    "github.com/jackc/pgx/v5/pgxpool"
)

func connectDB() (*pgxpool.Pool, error) {
    config, err := pgxpool.ParseConfig("postgres://user:pass@localhost:5432/mydb")
    if err != nil {
        return nil, err
    }

    config.MaxConns = 20
    config.MinConns = 5

    pool, err := pgxpool.NewWithConfig(context.Background(), config)
    if err != nil {
        return nil, err
    }

    if err := pool.Ping(context.Background()); err != nil {
        return nil, err
    }

    return pool, nil
}
```

### CRUD Operations

```go
// CREATE
func createUser(ctx context.Context, db *pgxpool.Pool, name, email string) (int, error) {
    var id int
    err := db.QueryRow(ctx,
        "INSERT INTO users (name, email) VALUES ($1, $2) RETURNING id",
        name, email,
    ).Scan(&id)
    return id, err
}

// READ
func getUser(ctx context.Context, db *pgxpool.Pool, id int) (*User, error) {
    var u User
    err := db.QueryRow(ctx,
        "SELECT id, name, email, created_at FROM users WHERE id = $1", id,
    ).Scan(&u.ID, &u.Name, &u.Email, &u.CreatedAt)
    if err != nil {
        return nil, err
    }
    return &u, nil
}

// READ ALL
func listUsers(ctx context.Context, db *pgxpool.Pool) ([]User, error) {
    rows, err := db.Query(ctx, "SELECT id, name, email FROM users ORDER BY id")
    if err != nil {
        return nil, err
    }
    defer rows.Close()

    var users []User
    for rows.Next() {
        var u User
        if err := rows.Scan(&u.ID, &u.Name, &u.Email); err != nil {
            return nil, err
        }
        users = append(users, u)
    }
    return users, rows.Err()
}

// UPDATE
func updateUser(ctx context.Context, db *pgxpool.Pool, id int, name string) error {
    _, err := db.Exec(ctx,
        "UPDATE users SET name = $1 WHERE id = $2",
        name, id,
    )
    return err
}

// DELETE
func deleteUser(ctx context.Context, db *pgxpool.Pool, id int) error {
    _, err := db.Exec(ctx, "DELETE FROM users WHERE id = $1", id)
    return err
}
```

### Prepared Statements

```go
func getUserPrepared(ctx context.Context, db *pgxpool.Pool, id int) (*User, error) {
    stmt, err := db.Prepare(ctx, "get_user",
        "SELECT id, name, email FROM users WHERE id = $1")
    if err != nil {
        return nil, err
    }

    var u User
    err = db.QueryRow(ctx, stmt.Name, id).Scan(&u.ID, &u.Name, &u.Email)
    return &u, err
}
```

### Transactions

```go
func transferMoney(ctx context.Context, db *pgxpool.Pool, from, to int, amount float64) error {
    tx, err := db.Begin(ctx)
    if err != nil {
        return err
    }
    defer tx.Rollback(ctx) // Rollback if not committed

    // Debit
    _, err = tx.Exec(ctx,
        "UPDATE accounts SET balance = balance - $1 WHERE id = $2",
        amount, from,
    )
    if err != nil {
        return err
    }

    // Credit
    _, err = tx.Exec(ctx,
        "UPDATE accounts SET balance = balance + $1 WHERE id = $2",
        amount, to,
    )
    if err != nil {
        return err
    }

    return tx.Commit(ctx)
}
```

## GORM (ORM)

```bash
go get gorm.io/gorm
go get gorm.io/driver/postgres
```

```go
import (
    "gorm.io/gorm"
    "gorm.io/driver/postgres"
)

type User struct {
    gorm.Model          // ID, CreatedAt, UpdatedAt, DeletedAt
    Name  string
    Email string `gorm:"uniqueIndex"`
    Age   int
}

func main() {
    dsn := "host=localhost user=postgres password=pass dbname=mydb port=5432"
    db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
    if err != nil {
        log.Fatal(err)
    }

    // Auto migrate
    db.AutoMigrate(&User{})

    // Create
    db.Create(&User{Name: "Aung", Email: "aung@test.com", Age: 25})

    // Read
    var user User
    db.First(&user, 1)                    // By ID
    db.Where("email = ?", "aung@test.com").First(&user)

    // Update
    db.Model(&user).Update("Age", 26)
    db.Model(&user).Updates(User{Name: "Updated", Age: 30})

    // Delete
    db.Delete(&user)

    // Find with conditions
    var users []User
    db.Where("age > ?", 20).Order("name").Find(&users)
}
```

## SQL Injection Prevention

```go
// ❌ Vulnerable — NEVER DO THIS
query := fmt.Sprintf("SELECT * FROM users WHERE name = '%s'", name)

// ✅ Safe — Parameterized query
db.QueryRow(ctx, "SELECT * FROM users WHERE name = $1", name)

// ✅ Safe — GORM
db.Where("name = ?", name).First(&user)
```

## Best Practices

1. **Connection pooling** — `pgxpool` သို့မဟုတ် `sql.DB`
2. **Context သုံးပါ** — Timeouts, cancellation
3. **Parameterized queries** — SQL injection prevention
4. **Transactions** — Data consistency
5. **Prepared statements** — Performance
6. **Error handling** — Database errors ကို wrap
7. **Migrations** — Schema version control

## နောက်တစ်ဆင့်

Web services အကြောင်းကို [15 — HTTP နှင့် Web Services](./15-web-services.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** database/sql ကို အရင် နားလည်ပါ — ORM မသုံးမီ basics ကို သိထားသင့်ပါသည်။
