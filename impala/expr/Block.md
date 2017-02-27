<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [Block Expression](#block-expression)
  - [Syntax](#syntax)
  - [Typing](#typing)
  - [Semantics](#semantics)
  - [Examples](#examples)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Block Expression

## Syntax

```rust
block_expr ::=  { statement* [ expr ] }
             | @{ statement* [ expr ] }
             | ${ statement* [ expr ] }
```
A [[Block]]-expression consists of a zero or more statements enclosed with a pair of braces.
Optionally, a [[Block]]-expression may end with an [[Expression]].
Additionally, a [[Block]]-expression may start with ```@``` or ```$```.

## Typing

The type of a [[Block]]-expression is the type of ```expr```.
If ```expr``` is elidid the type is unit: ```()```.

## Semantics

First, all statements consecutively evaluate.
Then, the closing ```expr``` (if present) evaluates.
This is the evaluation of the whole [[Block]]-expression.
If ```expr``` is elided, unit ```()``` is yielded.

## Examples

```rust
TODO
```
