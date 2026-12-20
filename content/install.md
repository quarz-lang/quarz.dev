+++
title = "Install"
template = "page.html"
+++

Quarz is installed from source: a version takes a few minutes to build.

## Requirements

- [Rust](https://www.rust-lang.org/tools/install) 1.96 or later, with Cargo.
- git, and a C toolchain (`cc`: gcc or clang).
- clang 15 or later, for `quarz build` (and `quarz test --release`),
  which writes LLVM IR and has clang compile it. `quarz run` does not
  need it.
- Linux on x86-64: CI runs there only, and other systems are untested.

## With mise

[mise](https://mise.jdx.dev) builds versions side by side and switches
between them per project, through the
[asdf-quarz](https://github.com/quarz-lang/asdf-quarz) plugin (which
works with [asdf](https://asdf-vm.com) too):

```sh
mise plugin add quarz https://github.com/quarz-lang/asdf-quarz
mise use -g quarz@0.1.0     # your default version
mise use quarz@0.1.0        # this project's, in its mise.toml
quarz --version
```

`mise ls-remote quarz` lists the versions released, and `quarz@ref:main`
builds the development version.

## From source

```sh
git clone --branch v0.1.0 https://github.com/quarz-lang/quarz.git
cd quarz
cargo build --release
```

The command is `target/release/quarz`: put `target/release` on your
`PATH`. If you copy the command elsewhere, copy `libquarz_vm.a` from the
same directory next to it too, or point `QUARZ_RT_LIB` at it:
`quarz build` (and `quarz test --release`) links this runtime library
into the executables it makes. `quarz run`, `check`, `repl`, `test` and
`doc` need only the command, which has the standard library's sources
built in.

## Run a program

With the examples of a checkout of the repository:

```sh
quarz run examples/hello.qz        # type-check and run
quarz check examples/shapes.qz     # type-check only
quarz build examples/shapes.qz -o shapes && ./shapes   # compile to a native executable
quarz repl                         # interactive session
```

A program runs the same with `quarz run` and compiled with `quarz build`;
the interpreter starts at once, the executable runs faster. `quarz test`
runs a cog's tests, and `quarz doc` shows the documentation of a name.

Next, read the [guide](@/guide/_index.md).
