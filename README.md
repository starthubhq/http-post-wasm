# HTTP POST WASM Module

A WebAssembly module for making HTTP POST requests, built with Rust and Waki.

## Prerequisites

- wasmtime (install with `brew install wasmtime` on macOS, or download from [wasmtime.dev](https://wasmtime.dev/))
- Rust with nightly toolchain

## Quick Start

1. Install wasmtime: `brew install wasmtime`
2. Build the WASM module: `cargo +nightly component build --release`
3. Run a test: `echo '["https://httpbin.org/post",{"Content-Type":"application/json"},{"message":"Hello World"}]' | wasmtime -S http ./target/wasm32-wasip1/release/http-post-wasm.wasm`

## Building

```bash
cargo +nightly component build --release
```

## Usage

### With wasmtime (Simplified Array Format)

```bash
echo '["https://httpbin.org/post",{"Content-Type":"application/json"},{"message":"Hello World"}]' \
  | wasmtime -S http ./target/wasm32-wasip1/release/http-post-wasm.wasm
```

### With headers and body (Simplified Array Format)

```bash
echo '["https://httpbin.org/post",{"Content-Type":"application/json","Authorization":"Bearer token"},{"name":"John","email":"john@example.com"}]' \
  | wasmtime -S http ./target/wasm32-wasip1/release/http-post-wasm.wasm
```

## Input Format

The module expects a simplified JSON array:
- **Position 0**: `"https://example.com"` - URL to POST to (required, string)
- **Position 1**: `{"Header-Name": "value"}` - Headers object (optional, object)
- **Position 2**: `{"key": "value"}` - Request body (optional, object)

Example:
```json
[
  "https://httpbin.org/post",
  {
    "Content-Type": "application/json",
    "Authorization": "Bearer token"
  },
  {
    "name": "John Doe",
    "email": "john@example.com"
  }
]
```

## Output Format

Returns a simplified JSON array:
- **Position 0**: `{"status": 200, "body": "..."}` - HTTP response

Example:
```json
[
  {
    "status": 200,
    "body": "{\"json\":{\"name\":\"John Doe\",\"email\":\"john@example.com\"},\"url\":\"https://httpbin.org/post\"}"
  }
]
```

## Implementation Notes

This is a pure WebAssembly module built with Rust and the Waki HTTP client:
- **WASI HTTP support** - uses WASI HTTP interfaces for network requests
- **Rust implementation** - compiled to WebAssembly for cross-platform execution
- **wasmtime execution** - requires wasmtime runtime with HTTP support (`-S http` flag)
- **JSON I/O** - reads JSON from stdin, outputs results to stdout

The module outputs results in the format: `::starthub:state::{json}` for integration with the StarHub platform.