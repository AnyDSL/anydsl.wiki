<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Build Instructions](#build-instructions)
  - [Quick Build](#quick-build)
  - [Verify your Installation](#verify-your-installation)
  - [Try out *hello world*](#try-out-hello-world)
  - [Troubleshooting](#troubleshooting)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Build Instructions

## Quick Build
```bash
git clone git@github.com:AnyDSL/anydsl.git
cd anydsl
cp config.sh.template config.sh
./setup.sh
```
You may also want to fine-tune ```config.sh``` before running ```setup.sh```.

## Verify your Installation

As pointed out by the build script, ensure that ```impala``` and your build of ```clang``` is in your path:
```bash
which impala
which clang
```

## Try out *hello world*

Invoking ```impala --help``` shows available options. 
As impala currently does not ship with a standard library, ```impala``` emits LLVM files. 
We link via ```clang``` small C-wrappers to communicate with the outside world and to build the final executable. So let's compile ```hello_world.impala```:
```bash
cd impala/test
clang infrastructure/call_impala_main.c -O2 -c      # compile wrappers
impala --emit-llvm -O2 codegen/hello_world.impala   # produce hello_world.bc
clang hello_world.bc call_impala_main.o             # link wrapper and 
hello_world.bc to executable
./a.out
```

## Troubleshooting

Please make sure that llvm and clang is properly built.
If you used to many threads (see your ```config.sh```), you may run out of memory during linking.