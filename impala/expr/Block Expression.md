<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [Block Expression](#block-expression)
  - [Syntax](#syntax)
  - [Typing](#typing)
  - [Evaluation](#evaluation)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Block Expression

## Syntax

```rust
block_expr ::=  { statement* [ expr ] }
             | @{ statement* [ expr ] }
             | ${ statement* [ expr ] }
```
A [[Block Expression]] consists of a zero or more statements enclosed with a pair of braces.
Optionally, a [[Block Expression]] may end with an [[Expression]].
Additionally, a [[Block Expression]] may start with ```@``` or ```$```.

## Typing

The type of a [[Block Expression]] is the type of ```expr```.
If ```expr``` is elidid the type is unit: ```()```.

## Evaluation

First, all statments consecutively evaluate.
Then, the closing ```expr``` (if present) evaluates.
This is the evaluation of the whole [[Block Expression]].
If ```expr``` is elidid, is unit ```()``` is yielded.
