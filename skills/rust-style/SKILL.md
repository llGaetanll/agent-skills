---
name: rust-style
description: >
  House style for Rust code: formatting, imports, spacing, logging, naming of unused things, and
  comments. Use whenever writing, editing, or reviewing Rust, setting up a new Rust repo, or adding
  a commit hook. Trigger on: Rust, cargo, rustfmt, imports, use statements, println, eprintln,
  logging, tracing, comments, doc comments, pre-commit hook, code style.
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

A pre-commit hook rejects any commit whose staged Rust files are not formatted:

```sh
#!/bin/sh
files=$(git diff --cached --name-only --diff-filter=ACMR -- '*.rs')
[ -z "$files" ] && exit 0

rustfmt +nightly --edition 2024 --check $files >/dev/null 2>&1 || {
    echo "pre-commit: staged code is not formatted; run cargo +nightly fmt --all and re-stage" >&2
    exit 1
}
```

Keep it in `.githooks/pre-commit` and point git at it with
`git config core.hooksPath .githooks`. That setting is local, so the repo's
README or agent instructions say to run it after cloning.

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

## Logging

`tracing` only. Never `println!`, `eprintln!`, or any other print.

## Unused things

No `_` prefix to silence an unused warning on a field or binding. If nothing
reads it, remove it.

## Comments

Agents writing code write no comments. See `references/comments.md` before
adding, editing, or reviewing any.
