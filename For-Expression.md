<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [Syntax](#syntax)
- [Typing](#typing)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Syntax

```
for_expr ::= 'for' param_list in map_expr block_expr
```

Note that in contrast to most imperative language like C/C++ or Java, a ```for```-construct is not a statement but an expression and, thus, yields a value.

# Typing

A ```for```-expression is syntactic sugar for:
```rust```
f(args, |param_list, break: fn(B)| -> ! block_expr)
```

We call ```f``` the [generator](https://en.wikipedia.org/wiki/Generator_(computer_programming)).
Impala implicitly declares two continuations which are usable inside ```block_expr```:

1. ```continue``` of type ```fn(C) -> !```. 
   Invoking this continuation re-enters the generator. 
   The ```param_list``` must have type ```C```.
2. ```break``` of type ```fn(B) -> !```.
   Invoking this continuation returns from the generator yielding something of type ```B```.

Since ```block_expr``` also calls the generator again, its type must be ```C```.
The type of the whole ```for``` expression is ```B```.

# Semantics

Since a ```for``` expression is just syntactic sugar, see [[Map Expression]].

# Examples

```rust
fn range(mut b: i32, e: i32, body(i32) -> ()) -> () {
    while b < e {
        body(b++)
    }
}

fn main(x: i32) -> () {
    for i in range(23, 42) {
        println(i);
    }
}
```
