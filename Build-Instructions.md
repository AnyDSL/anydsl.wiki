<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Contents**

- [Quick Build](#quick-build)
- [Verify your Installation](#verify-your-installation)
- [Try out *hello world*](#try-out-hello-world)
- [Troubleshooting](#troubleshooting)
- [Additional Tips](#additional-tips)
  - [yComp](#ycomp)
  - [Wiki](#wiki)
  - [Web Pages and Doxygen](#web-pages-and-doxygen)
  - [Vim](#vim)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Quick Build

```bash
git clone git@github.com:AnyDSL/anydsl.git
cd anydsl
cp config.sh.template config.sh
./setup.sh
```
You may also want to fine-tune ```config.sh```.
In particular, if you don't have a GitHub account with a working [SSH key](https://help.github.com/articles/generating-ssh-keys), set ```: ${HTTPS:=true}```.
This will clone all repositories via https.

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
# link wrapper and hello_world.bc to executable
clang hello_world.bc call_impala_main.o       
./a.out
```

# Troubleshooting

Please make sure that LLVM and clang is properly built.
If you used too many threads (see your ```config.sh```), you may run out of memory during linking.

# Additional Tips

## yComp

Install the [yComp](http://pp.ipd.kit.edu/firm/yComp) graph viewer to visualize Thorin graphs:
```bash
./scripts/install_ycomp.sh <install_dir>
```

## Wiki

Setup this wiki with a git hook to automatically generate a table of contents:
```bash
./scripts/setup_wiki.sh
```
You need [doctoc](https://github.com/thlorenz/doctoc) installed for this magic to work

## Web Pages and Doxygen

Setup web pages with:
```bash
./scripts/setup_wiki.sh
```
Now you can bump the online doxygen help with:
```bash
./scripts/update.sh (thorin | impala) [commit_sha1]
```
If you don't spedify a commit hash, ```master``` will be used.

## Vim

If you like [Vim](http://www.vim.org/), you might also like:
```bash
./scripts/setup_vim_projects.sh
```
As mentioned by the script, put this in your ```~.vimrc``` in order to automatically set your ```make``` variable in Vim:
```vimscript
if filereadable(".project.vim")
    source .project.vim
endif
```
