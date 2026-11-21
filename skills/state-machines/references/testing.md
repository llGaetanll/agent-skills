# Testing a machine

A test is a slice of events in and a list of actions out — no runtime, no
await, no mocks. Machines are testable precisely because they are boring.

Written by hand, though, that shape disappears: every step is a new vector, an
entry-point call, a length check and some index arithmetic, and the conversation
the test is *about* is buried in it. So drive machines through one macro — or,
in a language without macros, one small helper — instead.

## The harness

```rust
eval!(&mut machine,
    < EventUi::Started,
    > Action::ToProbe { action: ActionProbe::Sample { what: Probe::Wifi } },
    > Action::ToUi { action: ActionUi::Render { .. } },

    < EventUi::MenuToggled { menu: MenuId::Wifi },
    < EventUi::MenuToggled { menu: MenuId::Bt },
    > Action::ToUi { action: ActionUi::Render { .. } },
);
```

`<` is an event going in, `>` is an action expected out.

**One `eval!` per test, holding the whole conversation.** A test is one block
read top to bottom: every event it sends and every action it expects, in order.
Splitting it into a run of one-event blocks with code between them throws away
the thing the macro is for — the reader can no longer see which call produced
which action, and the batching stops meaning anything.

**Adjacent events are one batch.** A run of `<` lines goes into a single
entry-point call, and the `>` lines after them are exactly what that call must
produce — in order, nothing extra, nothing missing. A `<` after a `>` starts the
next batch. That is what lets a test say *these two clicks land together* as
opposed to *one, then the other*, which is usually the difference between the
bug and the fix.

**A trailing batch with no `>` asserts silence.** Zero expected actions is a
real assertion, not an omission: the events were accepted and the machine
deliberately did nothing. It only reads that way at the end, though — since a
`<` joins the open batch, mid-block silence has to be its own `eval!`.

**The `>` lines are patterns, not values.** Wildcards cover whatever the test
does not care about:

```rust
> Action::ToProbe { action: ActionProbe::Sample { .. } }
```

This is the load-bearing part. The macro expands to a pattern match, and
pattern matching needs no trait at all — which is how events and actions stay
free of an equality bound (rule 5). An equality-based harness would drag that
derive through every type they touch, and would force every test to spell out
fields it has no opinion about.

**A `>` line starting with `@` pins the whole action instead**, as a raw string
compared against its `{:?}`:

```rust
> @r#"ToProbe { action: Sample { what: Wifi } }"#,
```

A pattern cannot reach a value: it cannot compare a `String` to a sentence, say
that six rows are red, or that a countdown reads `Resend in 0:18`. Use `@` where
a value is the claim and a pattern where the shape is; most tests use both.
`Debug` prints variants unqualified, so the string reads `ToProbe { … }` where
the pattern would say `Action::ToProbe { … }`. The way to write one is to put in
`@r#""#`, run the test, and paste back what it says it got — after reading it,
since what it got may be the bug.

An action that runs to hundreds of lines of `Debug` is not worth pinning this
way. Small ones are, and pinning them whole is stronger than any pattern.

**A `>` line may bind and carry a block**, which runs when the action matches:

```rust
> Action::ToUi {
    action: ActionUi::Render {
        screen: ViewScreen::Ledger { view: ledger },
        ..
    },
} => {
    assert_eq!(rows(ledger).len(), 2, "the Uber is filtered out");
},
```

This is what an action too large to pin uses. The pattern takes out the one part
the test is about, the block says the one thing about it, and the rest is
neither written down nor asserted. It is also where an assertion on a value
belongs — inside the action that carried it, rather than loose at the bottom of
the test, so a failure already knows which action it was about.

**Time needs no syntax of its own.** It is an event, so a test that is *about*
time — staleness, backoff, a debounce — sends one:

```rust
eval!(&mut machine,
    < EventClock::Tick { now: T0 + Duration::from_secs(FRESH_FOR) },
    < EventUi::Requested { force: false },
    > Action::ToProbe { action: ActionProbe::Sample { .. } },
);
```

That is the same event the runtime sends, so the test drives the machine exactly
as the program does, with no test-only door into its state.

## What assertions are for

**Nothing searches the action list.** No `.iter().find(…)` for the render, no
`.filter(…).count()` of the fetches, no indexing into it, and no helper that
hands back "the action that came out" — a test that goes looking never says
which action carried what it found, or how many others there were. The `>` lines
are already every action in order, so "only the first turn fetches" is the list
itself rather than a count of it.

**An assertion says one simple thing.** A comparison between two values, or a
length. The moment an `assert_eq!` grows an `.iter().filter(…).count()`, an
`.any(…)`, or a subscript, the claim has moved into the expression and the
failure message stops naming it — rewrite it as a `>` line, a `@` pin, or a
binding block, which is where that claim was trying to go.

**An assertion on state is still fine, when the state is the claim.** A getter
the program itself calls, compared to a value:

```rust
eval!(&mut machine, … );

assert_eq!(machine.entries().len(), 2, "the ledger must not empty itself");
```

That split is deliberate. The macro owns the one thing that is awkward by hand —
batching and ordered pattern checks — and stays out of the way of a one-line
assertion on a value, which is usually the clearest thing to write.

**Every event on a `<` line is written out in full.** No helper that builds one,
no local holding one, no closure — the whole event, where it is sent.
`requested(false, vec![facts(None, false)])` cannot be read without going to
look up two definitions, which is worst in exactly the test somebody is reading
because it broke. A helper is fine *around* a test — the machine it starts from,
the clock it is set to — but not on a `<` line.

**No `<` or `>` line runs past 80 columns.** Written out in full is the rule; one
line is not. The macro parses tokens, so formatting is free, and an event that
does not fit is broken the way the formatter breaks any other literal —
outermost first, and whatever still fits on one line stays on one. A raw string
on a `@` line is the one thing that cannot be broken, so those run as long as
the `{:?}` they pin.

**A call and the answer to it are written together**, with a blank line between
one pair and the next, so the id that went out and the id that came back read as
the one exchange they are:

```rust
> Action::ToStore { call_id: 2, action: ActionStore::LoadUser { .. } },
< Event::FromStore { call_id: 2, event: EventStore::UserLoaded { .. } },

> Action::ToStore { call_id: 3, action: ActionStore::SaveUser { .. } },
< Event::FromStore { call_id: 3, event: EventStore::WriteSuccess },
```

**A test carries the smallest fixture that can make its claim, and sends only
the events that claim needs.** Two transactions on one day is what "a day
heading carries its net" is about; forty of them say the same thing while making
the expected value something only the fixture knows. `assert_eq!(shown.len(), 9)`
with a comment reading *nine food transactions in the captured feed* is a fact
about a file, not a claim about the machine, and it breaks whenever that file is
regenerated. The same goes for the tail after the claim: a test about whether a
fetch goes out stops at the `>` line that says so, and what happens when the
fetch lands is the next test's claim.

## How it is built

**It is already built.** The macro lives at github.com/llGaetanll/eval,
checked out at `~/files/github/eval` — one copy for every project. Depend on
it (`eval = { git = "https://github.com/llGaetanll/eval" }`, or a `path`
dependency to the sibling checkout when offline); never reimplement it. The
notes below describe that implementation, for changing it.

A proc macro, a couple of hundred lines. Worth knowing because the decisions are
small and each one shows up in the failure messages:

- **Parsing.** `<` parses the rest of the line as an expression, `>` as a
  pattern (`syn::Pat::parse_multi_with_leading_vert`), unless it is followed by
  `@`, which parses a string literal. Parsing the sides differently is the whole
  trick: an event is a value you construct, an action is a pattern you match or
  a text you pin.
- **The block after a pattern.** A `>` line may be followed by `=>` and a
  `syn::Block`, which expands into the match arm so the pattern's bindings are
  in scope. A block ends the line on its own brace, so the comma after one is as
  optional as it is on a `match` arm.
- **Batching happens at parse time.** The parser keeps a list of batches; a `<`
  on a batch that already has actions closes it and opens a new one. No runtime
  bookkeeping.
- **Count first, then patterns.** Each batch expands to an assertion on the
  action count before any pattern check, so a missing or extra action reports as
  *that*, rather than as a mismatch three lines further down.
- **One check per action, written out.** The checks are unrolled rather than
  looped so a failure can name the batch, the position, the pattern source and
  the pretty-printed value of what actually arrived. A `@` line prints both
  strings with `{:?}` instead — one action is one line, both in the test and in
  the message.
- **Tidy the pattern text.** Stringifying a token stream puts a space around
  every token, so a message would read `Action :: ToUi { action : … }`. A couple
  of string replacements on `" :: "`, `" : "` and `" , "` fix it. Cosmetic, and
  it is the only thing anyone reads when a test breaks.

Without macros, the same harness is a function taking a list of batches — see
`languages.md`. Keep the properties that matter: batching is explicit,
expectations are predicates rather than values, and a predicate can carry a
callback for the cases a predicate cannot reach.

## Where the tests live

**Every harness test lives in the integration test directory, never beside the
machine.** An inline test module grows until the file is mostly test, and the
rules it is testing are the part nobody can find any more. A machine file should
be short enough to read in one sitting; the conversations it can have are a
separate document.

It buys a second thing, and it is the one that matters more. An integration test
can only reach the public surface, so a test that wants to know whether a toggle
is still in flight has to ask a question the program can also ask — a getter,
the actions that came out — instead of reading a private field. Every time that
pinches, it has found either a missing accessor or a test asserting on the
machine's diary rather than its behaviour.

**Tests are split by the flow they are about, not by the file they came from.**
A flow gets a file, opening with its happy path end to end and following it with
that flow's alternatives. What belongs to no flow is named after the thing it is
about — the machine's own life, and the rules that guard every flow at once. A
test goes in the flow file when a reader looking up that flow would want it
there.

**Fixtures shared across those files live in one directory module**, so the
build does not compile it as a test binary of its own. It holds only what counts
as a helper around a test: the machine a test starts from, the clock it is set
to, a signature the machine will believe. Nothing in it builds an event.

Unit tests do stay inline: a parser, an icon threshold, a bit of arithmetic. The
line is whether the test drives the machine. If it uses the harness, it moves
out.

## The rest of it

**No snapshot testing.** Not inline, not in files, and no tool that writes the
expected value for you or updates it when it changes. A snapshot is accepted
rather than decided, and a suite of them is a suite nobody has read. `@` is not
that: it is written in by the person making the claim, one action at a time. It
does cost what a snapshot costs — add a field and every `@` carrying it fails —
and that is the trade taken knowingly. When a change breaks a pile of them, read
the new value before pasting it in; that reading is the difference.

**A bug is reproduced before it is fixed.** Write the test first, run it, and
watch it fail for the reason you think it fails. A test written after the fix
proves the code does what it now does; a test written before it proves the bug
was real and is gone.

The architecture supplies this rather than asking for it. Everything that
decides anything lives in a machine, and a machine is events in and actions out
with no clock and no IO — so every logical bug is some sequence of events
producing the wrong actions, and that sequence is a harness test. If a bug seems
not to be reproducible that way, the behaviour is in a runtime that should not be
deciding it.

**Test the bugs you had.** The scenarios worth writing down are the ones that
actually happened: buttons mashed, a drag racing a poll, a restart mid-flight.
Each one becomes a rule that cannot regress. The bug where one transaction
appeared three times was six lines: two `TransactionsLoaded` events carrying an
entry the ledger already held, and `assert_eq!(machine.entries().len(), 2)`.
