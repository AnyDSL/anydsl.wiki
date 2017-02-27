# Lexical Elements

# Identifiers

```rust
identifier ::= nondigit (nondigit | digit)*
```

# Keywords

Some identifiers are reserved *keywords* which have a special meaning in an impala program.

```rust
one of:
let
for
in
with
while
fn
int uint
i8 i16 i32 i64
u8 u16 u32 u64
float double
f16 f32 f64
```
Furthermore, ```return``, ```continue``` and ```break``` play a special role although they are technically not keywords.
See [[While]], [[If]], [[For]], [[Function]].

# Punctators

```rust
[ ] ( ) { } . ->
++ -- & * + - ~ !
/ % << >> < > <= >=
== != ^ | && || 
? : ; ...
= *= /= %= += -= <<= >>= &= ^= |=
, # ##
```
