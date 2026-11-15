---
title: Language Examples
---

# Language Examples

> **Status:** Illustrative Design Examples — These snippets demonstrate Photon's intended semantics and design direction; exact surface syntax is still being finalized.

## 1. Default Borrow (MVS) vs. Explicit `move`

```rust
// Parameters default to immutable borrow (`let`) or mutable projection (`inout`).
// Ownership transfer requires explicit `move`.
fn append_label(inout buf: String, label: String) {
    buf.push(label); // `label` is borrowed; no copy or move needed
}

fn consume_buffer(move buf: String) -> usize {
    buf.len() // `buf` is owned and dropped at end of scope
}
```

## 2. First-Class Types at Compile Time

```rust
// `Type` is a first-class value in `comptime` / staged functions.
comptime fn Pair(comptime A: Type, comptime B: Type) -> Type {
    struct {
        first: A,
        second: B,
    }
}
```

## 3. Nominal ADTs, Traits & Contracts

```rust
enum ParseError {
    UnexpectedToken(Span),
    UnexpectedEof,
}

trait Serializable {
    fn encode(self, inout out: ByteWriter) -> Result<(), IoError>;
}

fn divide(a: i64, b: i64) -> i64
    requires b != 0
{
    a / b
}
```

## 4. Annotations as Metadata Only

```rust
// Annotations provide optimizer or ABI metadata—never hidden semantic rewrites.
@inline
fn fast_path(x: u32) -> u32 {
    if @likely(x > 0) { x - 1 } else { 0 }
}
```

## Related Pages

* [[Design Principles]]
* [[Metaprogramming Model]]
* [[Memory Safety and Ownership]]
* [[Type System and Contracts]]
