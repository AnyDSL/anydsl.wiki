<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [Lexical Elements](#lexical-elements)
- [Identifiers](#identifiers)
  - [Keywords](#keywords)
- [Punctators](#punctators)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Lexical Elements

# Identifiers

```rust
identifier ::= nondigit (nondigit | digit)*
nondigit   ::= [_a-zA-Z]
digit      ::= [0-9]
```

## Keywords

Some identifiers are reserved *keywords* which have a special meaning in an Impala program.

```rust
one of:

as else enum extern fn for if impl in let mut static struct trait type while with
true false
bool int uint float double
i8 i16 i32 i64
u8 u16 u32 u64
f16 f32 f64
```
Furthermore, ```return```, ```continue``` and ```break``` play a special role although they are technically not keywords.

See [[Function Item]], [[While Expression]], [[If Expression]], [[For Expression ]], [[Function Expression]].

# Punctators

This tokens have a special meaning depending on the context they occur in:
```rust
[ ] ( ) { } . ->
++ -- & * + - ~ !
/ % << >> < > <= >=
== != ^ | && || 
? : ; ...
= *= /= %= += -= <<= >>= &= ^= |=
, # ##
```
