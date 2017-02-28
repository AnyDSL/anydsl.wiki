<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [With Expression](#with-expression)
  - [Syntax](#syntax)
  - [Typing](#typing)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# With Expression

## Syntax

```Rust
with param_list in f '(' args ')' block_expr
```

Note that in contrast to most imperative language like C/C++ or Java, a ```with```-construct is not a statement but an expression and, thus, yields a value.

## Typing

A ```with```-expression is syntactic sugar for:
```rust```
f(args, |param_list, break: fn(B)| -> ! block_expr
```

Additionally, impala implicitly declares the following continuation which is usable inside ```block_expr```:

* ```break``` of type ```fn()```.
  Invoking this continuation jumps to the pointer *after* the loop.


## Semantics

TODO

This expression is like a [[For Expression]]] without the creation of a ```continue``` continuation.

## Examples

```rust
```
