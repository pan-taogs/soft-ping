# soft-ping

A practical pipeline for batch jobs.

## Why

The goal is a small, predictable tool that is easy to read and easy to test.

## Features

- Preserves original file permissions
- Zero dependencies, single file
- MIT licensed

## Getting started

```bash
go install github.com//tiny-hash-kit@latest
```

## Usage

```go
import tiny_hash_kit

tiny_hash_kit.process('file.txt', limit=10)
```

## Roadmap

- Consider a config file option
- Publish prebuilt binaries

## License

MIT
