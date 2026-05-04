# 02 — Installation နှင့် Setup

> **အဆင့်:** 🟢 Beginner
> **ကြာချိန်:** ၂၀ မိနစ်
> **ရည်ရွယ်ချက်:** Go ကို install လုပ်ပြီး development environment setup လုပ်ရန်

---

## Go Download နှင့် Install

### Official Website

👉 [https://go.dev/dl/](https://go.dev/dl/)

## OS အလိုက် Install လုပ်နည်း

### Linux

```bash
# Tarball download နှင့် install
wget https://go.dev/dl/go1.22.0.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.22.0.linux-amd64.tar.gz

# PATH ထည့်ခြင်း (~/.bashrc or ~/.zshrc)
export PATH=$PATH:/usr/local/go/bin
export PATH=$PATH:$(go env GOPATH)/bin

# Reload
source ~/.bashrc
```

### macOS

```bash
# Homebrew ဖြင့် install
brew install go

# သို့မဟုတ် .pkg installer download လုပ်၍ install
```

### Windows

1. `.msi` installer ကို [go.dev/dl](https://go.dev/dl/) မှ download လုပ်ပါ
2. Double-click ဖြင့် run ပါ
3. Setup wizard အတိုင်း install လုပ်ပါ

## Install စစ်ဆေးခြင်း

```bash
# Go version
go version
# Output: go version go1.22.0 linux/amd64

# Go environment
go env
# GOPATH, GOROOT, etc. ပြပါမည်
```

## GOPATH နှင့် Workspace

```
$GOPATH/
├── bin/         ← Compiled binaries
├── pkg/         ← Package objects
└── src/         ← Source code (legacy, modules မသုံးတော့)
```

> 📝 Go Modules (go.mod) ကို သုံးပါ — GOPATH mode မလိုတော့ပါ။

## IDE Setup

### VS Code (အကြံပြုထားသည်)

1. [VS Code](https://code.visualstudio.com/) install လုပ်ပါ
2. **Go extension** install လုပ်ပါ (`golang.go`)
3. Tools install: `Ctrl+Shift+P` → `Go: Install/Update Tools`

### GoLand (JetBrains)

Full-featured Go IDE ဖြစ်ပါသည်။ Paid license လိုအပ်ပါသည်။

## First Module ဖန်တီးခြင်း

```bash
# Project directory ဖန်တီး
mkdir hello
cd hello

# Module initialize
go mod init hello

# Main file ဖန်တီး
cat > main.go << 'EOF'
package main

import "fmt"

func main() {
    fmt.Println("Hello, Go!")
}
EOF

# Run
go run main.go
# Output: Hello, Go!
```

## Go Commands Summary

| Command | ရည်ရွယ်ချက် |
|---------|-------------|
| `go version` | Version ကြည့်ခြင်း |
| `go env` | Environment variables |
| `go mod init <name>` | Module ဖန်တီးခြင်း |
| `go mod tidy` | Dependencies သန့်ရှင်းခြင်း |
| `go run <file>` | Compile + Run |
| `go build` | Compile |
| `go test` | Tests run |
| `go fmt` | Code formatting |
| `go vet` | Static analysis |
| `go get <package>` | Package install |
| `go doc <pkg>` | Documentation |

## နောက်တစ်ဆင့်

Go fundamentals ကို [03 — Go Fundamentals](./03-fundamentals.md) တွင် ဆက်လက် လေ့လာပါ။

---

> **အကြံပြုချက်:** `go fmt` ကို save လုပ်တိုင်း run ပါ — Go community တွင် formatting style တစ်ခုတည်း ရှိပါသည်။
