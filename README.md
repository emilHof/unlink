# Unlink

A lock-free stack that supports concurrent `push`, `pop`, `peek`, and `extend`.

## Installation

```toml
[dependencies]
unlink = "0.0.0-pre-release3.1"
```

## Usage

```rust
use unlink::Stack;

let stack = Stack::new();
stack.push(42);
let value = stack.pop().unwrap();
assert_eq!(*value, 42);
```

## License

MIT
