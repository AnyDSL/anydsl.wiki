# Thorin: **T**he **H**igher-**Or**der **In**termediate Representation

## Definitions

THORIN is an intermediate representation based on continuation-passing style (CPS). For an introduction to CPS please refer to [Wikipedia](http://en.wikipedia.org/wiki/Continuation_passing_style). This article also suggests [further reading](http://en.wikipedia.org/wiki/Continuation_passing_style#References) about CPS.

There exist three ways to define values in THORIN, called definitions:

1. Functions are definitions,
2. their parameters are definitions and
3. Primops are definitions.

Primops are a way to express simple acyclic calculations without using continuations. Primops induce an acyclic, functional data-flow graph which allows for simpler code analyses and transformations. Primops are not explicitly scheduled in functions. Instead, they are \"floating\", i.e., their data dependencies determine certain constraints where a primop may be scheduled.

### Constant Definitions

Functions are *constant*. Parameters are not *constant*. A primop `op` is called *constant* if and only if\ \* `op` is a nullary primop or\ \* `op` only uses constant arguments.

## Type System

### Primitive Types

#### Integer Types

THORIN does not distinguish between signed and unsigned integer types in its type system. Instead, integer primops either do not care about signedness (like `add`) or the operation itself determines whether a signed or an unsigned operation will be performed (like `sdiv` vs `udiv`). The following types are supported:

* `u1`
* `u8`
* `u16`
* `u32`
* `u64`

#### Floating-point Types

THORIN knows two floating-point types:

* `f32` (`float` in many C implementations)
* `f64` (`double` in many C implementations)

### Compound Types

#### Tuple Types (Sigma Types)

Tuple types called `sigma(...)` come in two flavors: *named* and *unnamed*. Two unnamed sigmas which are syntactically equivalent, are considered equal. However, named sigmas are only equal when their names are equal.

#### Function Types (Pi Types)

As function never return in CPS, function types do not posses a return type. The type `pi(t1, ... tn)` denotes the type of a function taking arguments of types `t1`, …, `tn`.

### Memory-Related Types

#### Frame type
The type of a stack frame `frame` is created by `enter` or destroyed via `leave`.

#### Memory monad type
THORIN uses a memory [monad](http://en.wikipedia.org/wiki/Monad*28functional_programming29) to capture changes in memory and side effects. The type of this monad is `mem`.

#### Pointer type
A pointer of type `T` is referred to as `ptr(T)`.

### Generics

THORIN features [impredicative polymorphism](http://en.wikipedia.org/wiki/Parametric_polymorphism#Impredicative_polymorphism) based on [System F](http://en.wikipedia.org/wiki/System_F). Programmers not familiar with System F can think of function templates in C++ while type checking is performed on the templated version of a function (as opposed to type checking just each template instantiation as in C++).

Generic types (or just *generics*) are THORIN's vehicle to express this parametric polymorphism. A generic `generic(f, i)` references its function `f`, which introduces the implicit for-all quantifier, and a number `i` in order to distinguish two or more generics introduces by the same function `f`.

## Functions and Parameters

The main ingredient of all THORIN programs are functions. In a classical compiler framework, there exist basic blocks and (usually first-order) functions. In THORIN, both concepts are represented by functions and yet THORIN's functions are more powerful than classic first-order representations: THORIN allows higher-order functions, i.e., you can pass functions as parameters to other functions.

Each lambda consists of a head and a body:

```
name(param_1 : type_1, ..., param_n : type_n) : pi(type_1, ..., type_n)
    target(arg_1, ..., arg_m)
```

### Function Head

The head is essentially just a parameter list `param_1`, …, `param_n` of type `type_1`, …, `type_n`. The type of this function is then `pi(type_1, ..., type_n)`.

### Function Body

The body of a function just consists of an invocation of `target` while passing `arg_1`, …, `arg_m` as arguments. The arguments `arg_1`, …, `arg_n` may be arbitrary definitions.

The `target` may either be 

* another function,
* a parameter (of function type) or
* a `select cond, t, f` where `cond` is of type `u1` and `t` and `f`
are again functions of type `pi()`. Note that neither `t` nor `f` are allowed to be parameters.

The latter construct allows to create branches. For example, the following Impala program

```
def main(i : int) -> int {
    a : int;
    if (i == 0)
        a = 23;
    else
        a = 42;

    return a;
}
```

translates to the following THORIN program:


```
main(i : u32, return : pi(u32)) : pi(u32, pi(u32))
    u1 cond = cmp_eq i, u32 0
    pi() to = select cond, if_then, if_else
    to()

if_then = lambda() : pi()
    next(23)

if_else = lambda() : pi()
    next(42)

next(a : u32) : pi(u32)
    return(a)
```

As already mentioned, primops are not explicitly scheduled in THORIN. Due to data dependencies of primops, several possible schedules are implied.  In order to make the THORIN output textual representable, AnyDSL decides on a schedule. This means, that a code placement algorithm places all primops into functions. The output we can see at the top is a scheduled version of the actual program representation. For this reason, it looks as if THORIN explicitly knows that `u1 cond = cmp_eq i, u32 0` must be within `main`. But again: This is not true. Only the code placement algorithm decided on a schedule. This is what we see.

## Primops

THORIN's primops are by design very similar to \"LLVM's instructions\":http://llvm.org/docs/LangRef.html. The reason for this is twofold: First, AnyDSL uses LLVM under the hood to generate code.  Similar design allows us to simplify our backend. Second, LLVM is a well-designed compiler IR. Many thoughts and ideas back LLVM. Hence, it is reasonable to build on top of this design.

### Literals

Literals are modelled by nullary primops, i.e., primops taking no further arguments.

#### PrimLit

Primitive literals exist for all primitive types: `u1`, `u8`, `u16`, `u32`, `u64`, `f32` and `f64`.

#### Any

A value which may be literally *any* value, i.e., anyone looking an `any` value may simply choose a value appropriate for its purpose.

#### Bottom

A value which is not a value. Sounds contradictory but useful for [data-flow analysis](http://en.wikipedia.org/wiki/Data_flow_analysis).

### Arithmetic Integer Primops

All arithmetic integer primops work on two definitions of the same type.  This type must be `u1`, `u8`, `u16`, `u32` or `u64`. This type is also the result type.

#### add
```
add a, b
```
Integer addition: `a + b`

#### sub
```
sub a, b
```
Integer subtraction: `a + b`

#### mul
```
mul a, b
```
Integer multiplication: `a + b`

#### sdiv
```
sdiv a, b
```
Signed division: `a / b`

#### udiv
```
udiv a, b
```
Unsigned division: `a / b`

#### srem
```
srem a, b
```
Signed remainder (aka modulo): `a % b`

#### urem
```
urem a, b
```
Unsigned remainder (aka modulo): `a % b`

#### and
```
and a, b
```
Bitwise AND: `a & b`

#### or
```
or a, b
```
Bitwise OR: `a | b`

#### xor
```
xor a, b
```
Bitwise XOR: `a ^ b`

#### shl
```
shl a, b
```
Shifts bits in `a` by `b` positions to the left: `a << b`. The least significant `b` bits are filled with `0`. If `b` is equal to or larger then the number of bits of `a`, the result will be `bottom`.

#### lshr
```
lshr a, b
```
Shifts bits in `a` by `b` positions to the right: `(unsgined) a >>> (unsgined) b`. The most significant `b` bits are filled with `0`. If `b` is equal to or larger then the number of bits of `a`, the result will be `bottom`.

#### ashr
```
ashr a, b
```
Shifts bits in `a` by `b` positions to the right: `(signed) a >> (signed) b`. The most significant `b` bits are filled with `a`'s most significant bit. If `b` is equal to or larger then the number of bits of `a`, the result will be `bottom`.

### Arithmetic Floating-Point Primops

All arithmetic floating-point primops work on two definitions of the same type. This type must be `f32` or `f64`. This type is also the result type.

#### fadd
```
fadd a, b
```
Floating-point addition: `a + b`

#### fsub
```
fsub a, b
```
Floating-point subtraction: `a - b`

#### fmul
```
fmul a, b
```
Floating-point multiplication: `a * b`

#### fdiv
```
fdiv a, b
```
Floating-point division: `a / b`

#### frem
```
frem a, b
```
Floating point remainder (aka modulo): `a % b`

### Relational Integer Primops

All relational integer primops work on two definitions of the same type.  This type must be `u1`, `u8`, `u16`, `u32` or `u64`. The result type is always `u1`. Except for the equal and unequal check, there is always a version which compares two integers interpreted as signed values and a version which compares two integers as unsigned values.

#### cmp_eq
```
cmp_eq a, b
```
Yields `1` if the operands are equal, `0` otherwise. No sign interpretation is necessary or performed.

#### cmp_ne
```
cmp_ne a, b
```
Yields `1` if the operands are unequal, `0` otherwise. No sign interpretation is necessary or performed.

#### cmp_ugt
```
cmp_ugt a, b
```
Interprets the operands as unsigned values and yields `1` if `a` is greater than `b`.

#### cmp_uge
```
cmp_uge a, b
```
Interprets the operands as unsigned values and yields `1` if `a` is greater than or equal to `b`.

#### cmp_ult
```
cmp_ult a, b
```
Interprets the operands as unsigned values and yields `1` if `a` is less than `b`.

#### cmp_ule
```
cmp_ule a, b
```
Interprets the operands as unsigned values and yields `1` if `a` is less than or equal to `b`.

#### cmp_sgt
```
cmp_sgt a, b
```
Interprets the operands as signed values and yields `1` if `a` is greater than `b`.

#### cmp_sge
```
cmp_sge a, b
```
Interprets the operands as signed values and yields `1` if `a` is greater than or equal to `b`.

#### cmp_slt
```
cmp_slt a, b
```
Interprets the operands as signed values and yields `1` if `a` is less than `b`.

#### cmp_sle
```
cmp_sle a, b
```
Interprets the operands as signed values and yields `1` if `a` is less than or equal to `b`.

### Relational Floating-Point Primops.

All relational floating-point primops work on two definitions of the same type. This type must be `f32` or `f64`. The result type is always `u1`. There is always a version which performs an ordered and one which performs an unordered comparison.

#### fcmp_oeq
```
fcmp_oeq a, b
```
Yields `1` if both operands are not a QNAN and `a` is equal to `b`.

#### fcmp_one
```
fcmp_one a, b
```
Yields `1` if both operands are not a QNAN and `a` is not equal to `b`.

#### fcmp_ogt
```
fcmp_ogt a, b
```
Yields `1` if both operands are not a QNAN and `a` is greater than `b`.

#### fcmp_oge
```
fcmp_oge a, b
```
Yields `1` if both operands are not a QNAN and `a` is greater than or
equal to `b`.

#### fcmp_olt
```
fcmp_olt a, b
```
Yields `1` if both operands are not a QNAN and `a` is less than `b`.

#### fcmp_ole
```
fcmp_ole a, b
```
Yields `1` if both operands are not a QNAN and `a` is less than or equal
to `b`.

#### fcmp_ueq
```
fcmp_ueq a, b
```
Yields `1` if either operand is a QNAN or `a` is equal to `b`.

#### fcmp_une
```
fcmp_une a, b
```
Yields `1` if either operand is a QNAN or `a` is not equal to `b`.

#### fcmp_ugt
```
fcmp_ugt a, b
```
Yields `1` if either operand is a QNAN or `a` is greater than `b`.

#### fcmp_uge
```
fcmp_uge a, b
```
Yields `1` if either operand is a QNAN or `a` is greater than or equal
to `b`.

#### fcmp_ult
```
fcmp_ult a, b
```
Yields `1` if either operand is a QNAN or `a` is less than `b`.

#### fcmp_ule
```
fcmp_ule a, b
```
Yields `1` if either operand is a QNAN or `a` is less than or equal to
`b`.

#### fcmp_uno
```
fcmp_uno a, b
```
Yields `1` if either operand is a QNAN.

#### fcmp_ord
```
fcmp_ord a, b
```
Yields `1` if both operands are not a QNAN.

### Conversion Primops

#### trunc
```
trunc a to T
```
The `trunc` primop truncates the high order bits in `a` and converts the remaining bits to `T`. The source size must be larger than the destination size. Thus, `trunc` cannot be a no-op cast. It will always truncate bits. Both the type of `a` and `T` must be of integer types.  The bit size of `a` must be larger than the bit size of `T`. Equal sized types are not allowed.

#### zext
```
zext a to T
```
The `zext` fills the high order bits of the value with `0` bits until it reaches the size of `T`. When zero extending from `i1`, the result will always be either `0` or `1`. Both the type of `a` and `T` must be of integer types. The bit size of `a` must be smaller than the bit size of `T. Equal sized types are not allowed.

#### sext
```
sext a to T@
```
The `sext` primop performs a sign extension by copying the sign bit (most significant bit) of `a` until it reaches the bit size of `T`. When sign extending from `i1`, the extension always results in `-1` or `0`.  Both the type of `a` and `T` must be of integer types. The bit size of `a` must be smaller than the bit size of `T`. Equal sized types are not allowed.

#### stof
```
stof a to T
```
The `stof` primop interprets `a`, which must be of integer type, as a signed integer quantity and converts it to `T`, which must be a floating-point type. If the value cannot fit in the floating point value, the result will be undefined.

#### utof
```
utof a to T
```
The `utof` primop interprets `a`, which must be of integer type, as an unsigned integer quantity and converts it to `T`, which must be a floating-point type. If the value cannot fit in the floating point value, the result will be undefined.

#### ftrunc
```
ftrunc a to T
```
The `fptrunc` primop truncates `a` to `T`. Both the type of `a` and `T` must be floating-point types whereas `a` must be larger than `T`. If the value cannot fit within `T` then the results are undefined. Equal sized types are not allowed. Currently, truncating `f64` to `f32` is the only possibility as THORIN features only `f32` and `f64` as floating-point types.

#### fext
```
fext a to T
```
The `fext` primop extends `a` to `T`. Both the type of `a` and `T` must be floating-point types whereas `T` must be larger than `a`. Equal sized types are not allowed. Currently, extending `f32` to `f64` is the only possibility as THORIN features only `f32` and `f64` as floating-point types.

#### ftos
```
ftos a to T
```
The `ftos` primop converts `a`, which must be of of floating-point type, into the nearest signed integer value of type `T` by rounding towards zero. Hence, `T` must be of integer type. If the value cannot fit in `T`, the result will be undefined.

#### ftou
```
ftou a to T
```
The `ftou` primop converts `a`, which must be of of floating-point type, into the nearest unsigned integer value of type `T` by rounding towards zero. Hence, `T` must be of integer type. If the value cannot fit in `T`, the result will be undefined.

#### bitcast
```
bitcast a to T
```
Converts `a` to `T` by reinterpreting `a`'s bit representation.  Thereby, `a`'s type and `T` must have the same bit size. Note that a `bitcast` is always a no-op as no computations are preformed.

### Tuple-Related Primops

#### tuple
```
tuple v1, ..., vn
```
Constructs a tuple with values `v1` till `vn`. The result will be of type `sigma(typeof(v1), ..., typeof(vn))`. It is allowed to construct the empty tuple. Note that a tuple containing constant definitions is considered constant.

#### extract
```
extract t, i
```
Extracts from `t`, which must be of sigma type, the (i-1)th value. The argument `i` must be a PrimLit of integer type and it must hold 0 \<= `i` \< num\_elems\_of(t). The result type is the type of the (i-1)th element in `t`.

#### insert
```
insert t, i, v
```
Constructs a new tuple of the same type as `t` (which must be of sigma type) by inserting `v` into the (i-1)th position in `t`. The argument `i` must be a PrimLit of integer type and it must hold 0 \<= `i` \< num\_elems\_of(t). Moreover, the type of `v` must be equal to the type of the (i-1)th element in `t`.

### Memory-Related Primops

The following primops deal with memory accesses. Thereby, we assume that `p` is of pointer, `m` of monad and `f` of frame type.

#### load
```
load m, p
```
Loads from monad `m` the value pointed to by `p`: `*p`. A `sigma(mem, typeof(*p)` is returned. This represents a new monad and the loaded value.

#### store
```
store m, p, v
```
Stores `v` a the location pointed to by `p` in the monad `m`. It must hold that `typeof(*p) = typeof(v)`. A new monad is returned.

#### enter
```
enter m
```
Creates a stack frame. A `sigma(mem, frame)` is yielded: a new monad and the stack frame.

#### leave
```
leave m, f
```
Destroys stack frame `f` and all other stack frames which have been created after `f` from monad `m`. A new monad is returned.

#### slot
```
slot f, i of T
```
Creates a stack slot of number `i` in frame `f` of type `T`. A pointer to this slot (of type `ptr(T)`) is returned. The purpose of index `i` is just to make stack slots unique. Dereferencing a pointer pointing to a slot which has been destroyed (via `leave`) yields undefined behavior.

### Miscellaneous Primops

#### keep
```
keep T
```
Type keepers are just an implementation trick to prevent type `T` to be destroyed by the *unused type elimination*. This is useful, if you have a type which is used over and over again. Simply, create the type once, create a type keeper, and your reference to this type will not become invalid.
