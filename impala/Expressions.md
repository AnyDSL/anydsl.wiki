<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [Expressions](#expressions)
  - [Syntax](#syntax)
  - [Precedence](#precedence)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Expressions

Impala is an expression-oriented language.
This means, that [[If]], [[While]] and [[For]] constructs are not [[Statements]] but [[Expressions]] that yield values.
It is perfectly fine and even encouraged to nest expressions.

## Syntax

```Rust
expr ::= array_expr
       | block_expr
       | fn_expr
       | for_expr
       | if_expr
       | tuple_expr
       | while_expr
```

## Precedence

Nesting of expressions disambiguated by according to this table:

TODO
