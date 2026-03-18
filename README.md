# homebrew-fard

Homebrew tap for [FARD](https://github.com/mauludsadiq/FARD) — a deterministic, content-addressed scripting language where every execution produces a cryptographic receipt.

## Install

```bash
brew tap mauludsadiq/fard https://github.com/mauludsadiq/homebrew-fard
brew install fard
```

## Quick start

```bash
fardrun new my-project
cd my-project
fardrun run --program main.fard --out ./out
cat out/result.json
```

## About

Every FARD program produces a SHA-256 receipt. Two runs on the same inputs produce the same digest on any machine.
