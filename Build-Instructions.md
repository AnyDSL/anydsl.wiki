<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [Quick Build](#quick-build)
- [Verify your Installation](#verify-your-installation)
- [Try out *hello world*](#try-out-hello-world)
- [Troubleshooting](#troubleshooting)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Quick Build
```bash
git clone git@github.com:AnyDSL/anydsl.git
cd anydsl
cp config.sh.template config.sh
./setup.sh
```
You may also want to fine-tune ```config.sh``` before running ```setup.sh```.

# Verify your Installation

As pointed out by the build script, ensure that ```impala``` and your build of ```clang``` is in your path:
```bash
which impala
which clang
```

# Try out *hello world*

Invoking ```impala --help``` shows available options. 
As impala currently does not ship with a standard library, ```impala``` emits LLVM files. 
We link via ```clang``` small C-wrappers to communicate with the outside world and to build the final executable. So let's compile ```hello_world.impala```:
```bash
cd impala/test
clang infrastructure/call_impala_main.c -O2 -c    # compile wrappers
impala --emit-llvm -O2 codegen/hello_world.impala # produce hello_world.bc
clang hello_world.bc call_impala_main.o           # link wrapper and 
                                                  # hello_world.bc to executable
./a.out
```

# Troubleshooting

* The build script assumes that you have a GitHub account with a working ssh-key for cloning the other accounts.
  See [Generating SSH keys](https://help.github.com/articles/generating-ssh-keys) in the [GitHub Help](https://help.github.com/) for help on this issue.

* Please make sure that LLVM and clang is properly built.
  If you used too many threads (see your ```config.sh```), you may run out of memory during linking.

* Both Thorin and Impala's cmake-based build system use *globbing* to specifiy their sources.
  This means, every ```*.cpp``` file in the source tree is considered a source file.
  The drawback is, though, that cmake is confused when you add or remove source files.
  This happens often when switching between branches.
  You must ```touch CMakeLists.txt``` to workaround this issue.
  See this [stackoverflow question](http://stackoverflow.com/questions/1027247/best-way-to-specify-sourcefiles-in-cmake) for more information. We are also using [this git post-merge hook](http://stackoverflow.com/a/17838951/2436175) to workaround this issue as much as possible.
