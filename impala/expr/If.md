<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [If Expression](#if-expression)
  - [Syntax](#syntax)
  - [Typing](#typing)
  - [Semantics](#semantics)
  - [Examples](#examples)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# If Expression

## Syntax

```Rust
if_expr ::= if expr_c block_expr_t [else block_expr_f ]
```

Note that in contrast to most imperative language like C/C++ or Java, ```if``` is an expression and not a statement.
The ```else``` clause is optional.

## Typing

The condition ```expr_c``` of an [[If]]-expression must be of type ```bool```.
Both ```block_expr_then``` and ```block_expr_else``` must be of the same type or of type ```<no-return>```.
If the optional ```else```-clause is elided, its type is unit: ```()```.

## Semantics

If ```expr_c``` evaluates to ```true```, the whole expression evaluates to ```block_expr_then```.
Otherwise, it evaluates to ```block_expr_else```.

Note that an [[If]]-expression is lazy.
This means, that ```block_expr_then``` or ```block_expr_else```, respectively, are evaluated after the whole [[If]]-expression has been evaluated.

## Examples

 ```rust
fn main(x: i32) -> i32 {
    if x == 0 {
        1
    } else {
        0
    }
}
```

```rust
let x = if sth == 0 { 23 } else { 42 };
```