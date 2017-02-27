<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [If Expression](#if-expression)
  - [Syntax](#syntax)
  - [Typing](#typing)
  - [Semantics](#semantics)
  - [Examples](#examples)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# For Expression

## Syntax

```Rust
for param_list in f(args) block_expr
```

Note that in contrast to most imperative language like C/C++ or Java, a [[For]]-construct is not a statement but an expression and, thus, yields a value.

## Typing

A [[For]]-expression is syntactic sugar for:
```rust```
f(args, |param_list, break: fn(B)| -> ! block_expr
```

Additionally, impala implicitly declares two continuations which are usable inside ```block_expr```:

1. ```continue``` of type ```fn(C)```. 
   Invoking this continuation jumps to the next iteration of this loop.
2. ```break``` of type ```fn()```.
   Invoking this continuation jumps to the pointer *after* the loop.

## Semantics

For ```e_c``` evaluates to ```true```, the whole expression evaluates to ```e_then```.
Otherwise, it evaluates to ```e_else```.
Note that this expression is lazy.
This means, that ```e_then``` or ```e_else```, respectively, are evaluated after the whole ```if```-expression has been evaluated.

## Examples

 
