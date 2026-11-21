---
name: rust-style
description: >
  House style for Rust code: formatting, imports, file layout, clippy, spacing, logging, naming of
  unused things, CLI argument parsing, and comments. Use whenever writing, editing, or reviewing
  Rust, setting up a new Rust repo, or adding a commit hook. Trigger on: Rust, cargo, rustfmt,
  clippy, lints, imports, use statements, module layout, one type per file, println, eprintln,
  logging, tracing, comments, doc comments, pre-commit hook, code style, clap, CLI, command-line
  arguments.
---

# Rust style

## Formatting

rustfmt, on nightly, with one option:

```toml
# rustfmt.toml
imports_granularity = "Item"
```

Every `use` names one item. Nightly is what makes the option take effect;
stable rustfmt ignores it.

A pre-commit hook rejects any commit whose staged Rust files are not
formatted or whose workspace has clippy lints:

```sh
#!/bin/sh
files=$(git diff --cached --name-only --diff-filter=ACMR -- '*.rs')
[ -z "$files" ] && exit 0

rustfmt +nightly --edition 2024 --check $files >/dev/null 2>&1 || {
    echo "pre-commit: staged code is not formatted; run cargo +nightly fmt --all and re-stage" >&2
    exit 1
}

cargo clippy --all-targets -q -- -D warnings >/dev/null 2>&1 || {
    echo "pre-commit: clippy is not clean; run cargo clippy --all-targets and fix the lints" >&2
    exit 1
}
```

Keep it in `.githooks/pre-commit` and point git at it with
`git config core.hooksPath .githooks`. That setting is local, so the repo's
README or agent instructions say to run it after cloning.

## Clippy

Every clippy lint is addressed before each commit: `cargo clippy
--all-targets` must be clean. Fix the code rather than `allow`ing the lint;
an `allow` is reserved for the rare case where the lint is wrong about the
code and the attribute documents a real constraint (for example a field that
exists only to keep an allocation alive for the kernel).

## Files

One type per file: each struct, enum, and trait lives in its own file named
after it in snake_case, re-exported from `lib.rs` or the parent module.
Binaries split the same way, with `main.rs` holding only `main` and wiring.
Type aliases, free functions, and `impl` blocks live beside the type they
serve; a file of only free functions (like a `wire` or `util` module) is
fine.

## Spacing

A blank line between logical groups of statements, and before a function's
final return expression.

```rust
fn next(&mut self) -> u64 {
    let id = self.next;
    self.next += 1;

    id
}
```

## CLI

Command-line arguments come from `clap`'s derive API: a struct (or enum of
subcommands) with `#[derive(Parser)]`, parsed once in `main` with
`Args::parse()`. Never hand-roll `std::env::args` parsing or use clap's
builder API.

```rust
#[derive(Parser)]
struct Args {
    /// Address to listen on
    #[arg(long, default_value = "127.0.0.1:8080")]
    listen: SocketAddr,
}
```

## Logging

`tracing` only. Never `println!`, `eprintln!`, or any other print.

## Unused things

No `_` prefix to silence an unused warning on a field or binding. If nothing
reads it, remove it.

## Comments

Agents writing code write no comments. See `references/comments.md` before
adding, editing, or reviewing any.
