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

Note that in contrast to most imperative language like C/C++ or Java, ```if``` is an expression and not a statemnt.
The ```else``` clause is optional.

## Typing

The condition ```e_c``` of an ```if``` expression must be of type ```bool```.
Both ```e_then``` and ```e_else``` must be of the same type or evaluate to ```<no-return>```.
If the optional ```else```-clause is elided, its type is unit: ```()```.

## Semantics

If ```e_c``` evaluates to ```true```, the whole expression evaluates to ```e_then```.
Otherwise, it evaluates to ```e_else```.
Note that this expression is lazy.
This means, that ```e_then``` or ```e_else```, respectively, are evaluated after the whole ```if```-expression has been evaluated.

## Examples

 
