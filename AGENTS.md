# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is a **Protocol Buffer definition repository** for an e-commerce platform built on the [go-zero](https://github.com/zeromicro/go-zero) framework. It stores `.proto` source files and uses `goctl` to auto-generate Go gRPC client stubs. This is **not** a runnable application — it is a shared schema/contract repo.

### Required system tools

- `protoc` (Protocol Buffer compiler) — `sudo apt-get install -y protobuf-compiler`
- `clang-format` — `sudo apt-get install -y clang-format`
- Go protoc plugins and goctl are installed to `~/go/bin` (ensure `$HOME/go/bin` is in `$PATH`)

### Key commands

| Task | Command |
|---|---|
| Format proto files | `find . -name "*.proto" -not -path "./generated/*" -exec clang-format -i -style=Google {} \;` |
| Generate Go gRPC client code | `./scripts/generate-client.sh` |
| Compile proto files (verify syntax) | `protoc --go_out=/tmp/out --go-grpc_out=/tmp/out -I=<dir> <file>.proto` |
| Makefile targets | `make proto-format`, `make gen` |

### Gotchas

- The `scripts/proto-format.sh` and `scripts/gen.sh` scripts reference `../protocol` — they assume this repo is checked out as a git submodule under a parent directory. Run `clang-format` directly or use `scripts/generate-client.sh` instead.
- `promotion/core/common.proto` has no `service` definition, so `goctl rpc protoc` will skip it with a warning — this is expected.
- The `generated/` directory contains pre-existing goctl scaffolding. Some modules (`tax`, `box/core`) have import path mismatches in the generated logic stubs; this does not affect the proto compilation or the gRPC client code itself.
- `go mod tidy` in generated subdirectories will auto-upgrade the Go toolchain (go >= 1.24) due to dependency requirements.
