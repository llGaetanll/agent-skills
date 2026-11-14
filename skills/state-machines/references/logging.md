# Logging a turn

A replay is only as good as the recording, so the runtime writes down every turn
it takes: the events that went in, and the actions that came back out.

**Two lines per turn, paired by an id.** The events list is one line, the
actions list it produced is the next, and both carry the same `id=` so a log
read months later still says which batch answered which. One line each, not one
per element — the batch is the unit that matters, because it is the unit the
entry point was called with and the unit a replay would feed back in.

```
2026-08-24T18:42:03.401Z 6e917a6 TRACE state -> events id=17 n=2 [MenuToggle(Wifi), MenuToggle(Bt)]
2026-08-24T18:42:03.402Z 6e917a6 TRACE state <- actions id=17 n=3 [CloseWindow("menu-wifi"), OpenWindow("menu-bt"), SetVars(…)]
```

**Turns log at trace level.** A turn happens on every tick and every IO
result, so it is the noisiest thing a program does, and at info it drowns
everything else. Logging turns at all is a stopgap: they belong in binary
telemetry, which can be recorded in full and filtered later.

`->` and `<-` mean only *what went in* and *what came out*. Anything the runtime
then makes of an action is a decision of its own and gets its own line.

**Every line carries the build.** The first six characters of the commit sha,
captured at build time — in Rust, a `build.rs` that shells out to
`git rev-parse --short HEAD` and exports it as an env var the binary reads with
`env!`; elsewhere, whatever the build system's equivalent is. Make the build
rerun when `.git/HEAD` and `.git/refs` change, and make a tree with no git at
all still build — log `unknown` rather than nothing. A log without the commit is
a log that cannot be lined up against a source tree, and the build a report
arrives for is always one nobody has checked out.

**Everything goes through the structured logger. Nothing prints.** No bare
print, no hand-rolled logger, anywhere — a print is a line that skips the level,
the fields, the file and the sha, and it is exactly the line missing from the
log you are handed. The one exception is a command whose *output is the point*:
a `dump` subcommand writes its answer to stdout, because that is the program's
result rather than a record of it. Everything else is an event with structured
fields, and spans give the surrounding context for free.

**The file rotates in place.** Logs go somewhere appropriate for the platform
(on Linux, under `$XDG_STATE_HOME/<program>/`), capped at a maximum size and
rotated, so the oldest turns fall off the end as new ones arrive. A ring buffer
on disk: bounded forever, and always holding the most recent history, which is
the part a bug report needs.

**Debug formatting is what makes this possible**, which is why it is the one
derive events and actions always carry (rule 5).

## Where the recording leads

The point of the recording is that it can be fed back in. A trace is the event
lists in order; replaying it means constructing the machine the same way and
calling the same entry point with the same batches, then comparing the actions
that come out against the ones that were logged. A divergence is either a fixed
bug or a rule that was not as deterministic as it looked.

Two things keep that reachable, and both are rules from the main skill:

- **Rule 2** — no clock, randomness, or environment read inside. Every one of
  those is an event, so it is in the trace.
- **Rule 9** — no foreign types in the alphabet. You can only write an encoder
  and decoder for types you control, so the alphabet has to be yours.

A trace file plus a shrinker (drop events, re-run, keep the smallest input that
still diverges) turns an unreproducible report into a minimal test. Build the
logging as if that exists even before it does; it costs nothing and the
alternative cannot be retrofitted.
