# Testing a machine

A test is a slice of events in, a list of actions and a state to assert on out —
no runtime, no await, no mocks. Machines are testable precisely because they are
boring.

Written by hand, though, that shape disappears: every step is a new vector, an
entry-point call, a length check and some index arithmetic, and the conversation
the test is *about* is buried in it. So drive machines through one macro — or,
in a language without macros, one small helper — instead.

## The harness

```rust
eval!(&mut state,
    < EventUi::Started,
    > Action::ToProbe { action: ActionProbe::Sample { what: Probe::Wifi } },
    > Action::ToUi { action: ActionUi::Render { .. } },

    < EventUi::MenuToggled { menu: MenuId::Wifi },
    < EventUi::MenuToggled { menu: MenuId::Bt },
    > Action::ToUi { action: ActionUi::Render { .. } },
);
```

`<` is an event going in, `>` is an action expected out. The whole vocabulary is
those two symbols; there is nothing else to learn.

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

**Time needs no syntax of its own.** It is an event, so a test that is *about*
time — staleness, backoff, a debounce — sends one:

```rust
eval!(&mut state,
    < EventClock::Tick { now: T0 + Duration::from_secs(FRESH_FOR) },
    < requested(false),
    > Action::ToProbe { action: ActionProbe::Sample { .. } },
);
```

That is the same event the runtime sends, so the test drives the machine exactly
as the program does, with no test-only door into its state.

**Everything else is a plain assertion after the macro.** The macro covers the
actions; the state the machine is left in is checked the ordinary way:

```rust
eval!(&mut state, … );

assert_eq!(state.entries().len(), 2, "the ledger must not empty itself");
```

That split is deliberate. The macro owns the one thing that is awkward by hand —
batching and ordered pattern checks — and stays out of the way of everything a
normal assertion already does well.

## How it is built

A proc macro, a couple of hundred lines. Worth knowing because the decisions are
small and each one shows up in the failure messages:

- **Parsing.** `<` parses the rest of the line as an expression, `>` as a
  pattern (`syn::Pat::parse_multi_with_leading_vert`). Parsing the two sides
  differently is the whole trick: an event is a value you construct, an action
  is a pattern you match.
- **Batching happens at parse time.** The parser keeps a list of batches; a `<`
  on a batch that already has actions closes it and opens a new one. No runtime
  bookkeeping.
- **Count first, then patterns.** Each batch expands to an assertion on the
  action count before any pattern check, so a missing or extra action reports as
  *that*, rather than as a mismatch three lines further down.
- **One check per action, written out.** The checks are unrolled rather than
  looped so a failure can name the batch, the position, the pattern source and
  the pretty-printed value of what actually arrived.
- **Tidy the pattern text.** Stringifying a token stream puts a space around
  every token, so a message would read `Action :: ToUi { action : … }`. A couple
  of string replacements on `" :: "`, `" : "` and `" , "` fix it. Cosmetic, and
  it is the only thing anyone reads when a test breaks.

Without macros, the same harness is a function taking a list of batches — see
`languages.md`. Keep the two properties that matter: batching is explicit, and
expectations are predicates rather than values.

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

Unit tests do stay inline: a parser, an icon threshold, a bit of arithmetic. The
line is whether the test drives the machine. If it uses the harness, it moves
out.

## The rest of it

**No snapshot testing.** Not inline, not in files. A snapshot asserts on a
string, so it passes or fails on formatting and debug output nobody chose
deliberately. A pattern says what the test actually cares about and ignores the
rest.

**Tests may assert freely.** A one-line assertion on a value is usually the
clearest thing to write. What assertions are not for is driving a machine.

**Test the bugs you had.** The scenarios worth writing down are the ones that
actually happened: buttons mashed, a drag racing a poll, a restart mid-flight.
Each one becomes a rule that cannot regress.
