---
name: state-machines
description: >
  Build a program as a deterministic state machine: events in, actions out, all IO at the edge.
  Use when writing or reviewing anything with interacting state — a UI, a daemon, a controller, an
  agent loop, a protocol, a game, a sync engine — or when a bug involves ordering, races, stale
  derived data, a clock, or "it only happens sometimes". Covers the event/action split, the rules a
  machine follows, waiting without sleeping, naming and layout, logging a turn for replay, and a
  pattern-based test harness. Trigger on: state machine, event loop, reducer, event sourcing,
  replay, deterministic, race condition, "where should this logic live".
---

# State machines

A design that has been built more than once and whose traps are known. The core
claim: **put every decision in a synchronous, clock-free machine, and every
side effect in a thin runtime that does no deciding.** Everything below follows
from that.

Examples are Rust because that is where this was worked out. The design is not
Rust-specific — see `references/languages.md` for the same shape in TypeScript,
Python, and Go.

## Keep state and IO apart

- **IO** — sockets, subprocesses, the filesystem, the DOM, an HTTP client, a
  model API. Plain functions over plain data: do the thing, parse the result,
  map it onto the machine's own types. Nothing here decides anything.
- **State** — the machine. Synchronous. No clock, no sockets, no files, no
  `await`. It owns every rule.

A parser can then be run from a test, and a rule can be exercised with no world
attached. Neither is entangled with the other.

## Events in, actions out

1. Something happens — a click, a request returns, a timer fires. That is an
   **event**: a plain tagged value, nothing more.
2. The event goes into the machine, which holds all the state and updates it
   synchronously. It reads no clock, opens no socket, awaits nothing. It emits
   nothing either — see [Handle everything, then decide once](#handle-everything-then-decide-once).
3. Once every event in the batch has landed, the machine is asked what should
   happen now. What it hands back are **actions**: the IO. A thin runtime
   carries them out, and whatever comes back enters as the next event.

The loop is `event -> machine -> action -> IO -> event`, and the only part with
a decision in it is the one part that cannot touch the outside world.

### Why

A log of the events is a recording of the session. Replay it and you get the
same state and the same actions — so a bug reported with no repro can still be
found, fixed, and kept as a test. A bug seen once never comes back. If a
decision can instead depend on a clock, a race, or which of two things happened
to finish first, none of that holds and you are guessing.

## The rules a machine follows

A new machine follows all of them.

1. **One entry point, and it is the only way state changes.** The fields are
   private. A public field is a way to mutate state without an event, which is
   the one thing this design exists to prevent.

2. **Time arrives as an event.** The clock is read at the edge, by the runtime,
   and sent in as an ordinary event like any other. Nothing inside reads one —
   that is what makes a replay land where it did the first time. Same for
   randomness, environment, and IO results. Startup is an event too: the
   runtime parses its arguments and reads the environment, and sends the raw
   values in. What they default to is a rule, so the machine resolves it. See
   [Waiting without sleeping](#waiting-without-sleeping).

3. **Nothing derived is stored.** Filtering, grouping, totals, the rendered
   view, the request plan — computed on the way out. A field that could be
   recomputed is a field that can disagree with itself. Most old bugs live
   exactly there.

4. **Make illegal states unrepresentable.** One `Option<MenuId>`, not a boolean
   per menu: two-open then does not exist as a value, so no sequence of events
   can reach it. Prefer this over a rule that has to be enforced everywhere.

5. **Derive as little as possible on events and actions.** Debug/inspect
   formatting for logging and failure messages; cloning only where something
   must own one. Not equality — tests should match on patterns, and an equality
   bound spreads through every type it touches.

6. **No panics.** Debug-only assertions for invariants, an explicit
   unreachable for a provably impossible case, a result type for anything
   depending on input or IO.

7. **Split by ownership, not by screen.** A sub-machine is worth it when one
   component owns state nothing else reads. Shared data stays on the parent —
   two copies are two copies that can disagree. Sub-machines do not handle
   events themselves: the parent routes to them, so there is still exactly one
   way anything changes. A child that needs something of its parent asks; the
   parent decides.

8. **Anything that is a rule belongs in the machine, even when it looks like
   IO's business.** "May I send this yet?", "should this be open?", "how often
   should this be sampled?", "how long do I back off?" are all arithmetic over
   state, so they live in the machine rather than being guessed at by the
   runtime.

9. **Events and actions are built from primitives and your own types, nothing
   else.** An integer, a string, a duration — or a type you declared, itself
   following the same rule all the way down. No type from a dependency ever
   appears in a payload: not a generic JSON value, not a library's error enum,
   not a handle from whatever package produced the data. A foreign type in the
   alphabet is a dependency reaching through the machine's front door, so its
   version bump becomes a change to the vocabulary the whole program shares.
   And the alphabet has to be yours to encode: a trace on disk can only be
   written for types you control. Map foreign data onto your own types at the
   edge, where the parsing already happens.

10. **The alphabet grows only on demand.** A group or variant is added when a
    flow being built needs it, never ahead of it. An empty group or a variant
    nothing sends is a guess about the program's future.

## Waiting without sleeping

A machine often needs to wait: back off before retrying, hold a notification
for five seconds, do not re-sample more than once a minute. That is a rule, so
by rule 8 it belongs in the machine — but sleeping is IO.

**The runtime ticks; the machine decides.** Once a second the runtime reads the
system clock and sends it in as an ordinary event:

```rust
enum EventClock {
    Tick { now: Instant },
}
```

The machine stores it and answers *can I do this yet* from what it holds. The
tick is what keeps that stored time moving when nothing else is happening.

**The time is a payload, not an argument to the entry point.** An argument is
invisible from the outside: it never appears in the event log, so a recorded
session cannot be replayed and a clock-dependent bug cannot be reproduced. As
an event it is recorded like everything else.

Every waiting rule is then arithmetic the machine can do on the spot:

```rust
if self.now.duration_since(self.last_sampled) >= self.interval {
    actions.push(Action::ToProbe { action: ActionProbe::Sample { what } });
    self.last_sampled = self.now;
}
```

So "wait five seconds, then do X" is never a sleep anywhere. It is *X has not
happened yet and now is not yet five seconds past* — asked again on every tick,
answered the same way every time it is replayed.

**A second is close enough.** The machine's clock is a rounded copy of the real
one, deliberately: a rule needing finer resolution than the tick is a rule about
to depend on scheduling luck. Pick the tick to suit the coarsest thing that has
to feel responsive and leave it there.

**A test moves time the same way a program does.** There is no back door, no
`set_now`: a test that is *about* time sends the tick it wants, which is the
same event the runtime would have sent.

## The shape of the types

Events and actions are the vocabulary the whole program shares, so name where
they came from and where they are going:

```rust
enum Event {
    FromUi { event: EventUi },          // a click, a menu toggled
    FromClock { event: EventClock },    // a tick
    FromProbe { event: EventProbe },    // a snapshot arrived, a command failed
}

enum Action {
    ToUi { action: ActionUi },          // render this, open that
    ToProbe { action: ActionProbe },    // sample this now
}
```

Grouping by origin keeps a match readable as the program grows, and makes a
recorded log read as a story rather than a flat list.

The variants are structs, not tuples, so a group can grow a field beside its
payload without changing shape: `ToStore { request_id, action }` is the same
variant with one more name in it (see [Matching a request to its
result](#matching-a-request-to-its-result)).

## The shape of the machine

The machine owns its state and mutates it in place. Applying events and asking
for actions are two separate calls:

```rust
impl Machine {
    pub fn handle_events(&mut self, events: &[Event]) {
        for event in events {
            self.handle_event(event);
        }
    }

    pub fn emit_actions(&mut self, actions: &mut Vec<Action>) { … }

    fn handle_event(&mut self, event: &Event) {
        match event {
            Event::FromUi { event } => self.handle_event_ui(event),
            Event::FromClock { event } => self.handle_event_clock(event),
            Event::FromProbe { event } => self.handle_event_probe(event),
        }
    }

    fn handle_event_ui(&mut self, …) { … }
    fn handle_event_probe(&mut self, …) { … }
}
```

Those two are the only public entry points; everything under the first is one
function per event group, mirroring the enums. The dispatcher does nothing but
dispatch, so arms stay small and each group's rules sit in one place. Actions
are pushed into a buffer the caller owns, so a turn costs one allocation and a
replay can reuse the same one.

### Handle everything, then decide once

**Handling an event never emits an action.** It only moves state. A turn is
every event applied, and *then* one emit over the state they left behind.

A batch is not a list of independent things — it is one situation, and the
answer to it is only knowable once all of it has been seen. Two menu clicks
that arrive together are not "open Wi-Fi, then close Wi-Fi and open Bluetooth".
They are "Bluetooth is open now", and the only correct output is the one action
that makes that true. A machine emitting as it goes cannot know that: it has
already spoken by the time it reads the second click. Every half-open panel,
every doubled command, every window closed a frame after it opened, comes from
answering an event before the batch is over.

```rust
machine.handle_events(&events);
machine.emit_actions(&mut actions);
```

**Emitting takes `&mut self`, and that is not an oversight.** The derived
getters are read-only and idempotent: ask twice, no harm. Actions are not.
Asking twice to join a network joins it twice. So the machine has to remember
what it has already asked for and emit only the difference, which is a write.
In practice it already holds exactly that: the field that says a toggle is in
flight, or a capture is running, is what stops the same action going out on the
next turn. Those fields were always the answer to *may I send this yet?* — this
is where the question gets asked.

**Sub-machines have the same two calls**, which is what makes them compose. The
parent routes each event down as it applies it, then asks each child for its
actions afterwards. Nothing about a child changes when it stops being a child.

**Do not use it as an outbox.** Pushing actions onto a field while handling an
event and draining it at emit time looks the same from outside and gets none of
the benefit: the decisions were still made one event at a time. What the emit
reads is *state*, and what it emits is the gap between what the state says
should be true and what has already been asked for.

### Lifecycle at the top

A machine that starts and stops says so first, as one enum, held in the
machine's `state` field:

```rust
struct MachineDaemon {
    state: StateDaemon,
}

enum StateDaemon {
    Stopped,
    Starting(MachineStarting),
    Started(MachineStarted),
    Stopping,
}
```

Each phase with work of its own is a sub-machine, named after its variant, and
it lives inside the variant for its phase. Startup state then cannot outlive
startup: once the machine is `Started`, there is no `MachineStarting` left to
read by mistake. The parent routes events to the phase it is in, and the phase
is the parent's to change.

## Matching a request to its result

An action that asks for something and the event that answers it are one
exchange, and the machine has to know which answer belongs to which question.
So an action that expects a result carries an ID, and the event bringing the
result back echoes it:

```rust
enum Action {
    ToStore { request_id: RequestIdStore, action: ActionStore },
}

enum Event {
    FromStore { request_id: RequestIdStore, event: EventStore },
}
```

- **The machine mints the ID** from a counter in its own state. The runtime
  only echoes it, so a replay mints the same IDs.
- **A result the machine is not waiting on is ignored.** The step that asked
  holds the ID it is waiting for, and an answer carrying any other ID is stale
  or stray. Dropping it is what makes a late reply after a retry harmless.
- **One ID type per destination.** `RequestIdStore` and `RequestIdNet` are
  different types, so an ID for one kind of request cannot be read as another.
  Drawing them all from one counter keeps every ID in a log unique.

This fits exchanges that are one to one: one action out, one event back. Many
are. An action answered by a stream of events, by none, or by events that also
arrive unasked needs more than an ID, and is its own design problem.

## The runtime on the other side

Every program is two pieces: a machine that decides and a runtime that acts.
The runtime mirrors the machine's shape, so an action and the thing carrying it
out sit at the same depth:

```rust
impl Runtime {
    pub fn run() { … }                                 // the only public fn

    fn perform_actions(&mut self, actions: &[Action], events: &mut Vec<Event>) { … }
    fn perform_action(&mut self, action: &Action, events: &mut Vec<Event>) { … }
    fn perform_action_probe(&mut self, action: &ActionProbe, events: &mut Vec<Event>) { … }
}
```

`perform_action` only dispatches. Each performer below it pushes its own
result, at the bottom, where the result is known: into the turn's event buffer
when the work is synchronous, or as a future that resolves to the answering
event when it is not. Nothing in between hands an event back up the stack.

For an async program, start from `references/runtime.md`: the loop, the set of
in-flight futures, signal handling, and where errors go.

One turn is: collect events, hand them all to the machine, ask it for the
actions they add up to, carry those out, log both. Whatever the IO produces
re-enters as the next event, which closes the loop. Only the entry point is
public — everything else is reachable solely by carrying out an action, so
nothing can do IO without an action asking for it.

The runtime is also where reconciliation belongs: diff the derived view against
what was last published, diff the derived window list against what is open,
retune the intervals. The machine says what should be true; the runtime makes it
true without remembering anything twice.

## Naming and layout

The prefix goes first in both the type and the file name, so a directory
listing sorts by kind and says what it is at a glance:

| Thing | Type | File |
| --- | --- | --- |
| The machine | `MachineBar`, `MachineWifi` | `machine_bar.rs`, `machine_wifi.rs` |
| Its phases | `StateBar`, `StateWifi` | beside the machine, in the same file |
| The IO half | `RuntimeDaemon` | `runtime_daemon.rs` |
| Events | `EventUi`, `EventProbe` | `event_ui.rs`, `event_probe.rs` |
| Actions | `ActionUi`, `ActionProbe` | `action_ui.rs`, `action_probe.rs` |
| Wire types | `WireVars` | `wire_vars.rs` |

**One event or action group per file.** A file per group scales; a single
`events.rs` does not.

Spell words out: `server-main`, not `srv-main`.

## Going further

- `references/testing.md` — the test harness: a slice of events in, ordered
  action patterns out, batching as syntax, pinning a value and asserting on a
  binding, what an assertion is allowed to say, where the tests live, and how to
  build the macro. **Read this before writing tests for a machine.**
- `references/runtime.md` — a starter async runtime in Rust on tokio: one
  loop, in-flight calls as a `FuturesUnordered` of thunks, signals on their own
  channel, failures as events, and the machine saying when to stop. **Start a
  new runtime from this.**
- `references/logging.md` — logging a turn so it can be replayed: two lines per
  turn, the build sha on every line, nothing prints, the log rotates.
- `references/languages.md` — the same shape in TypeScript, Python, and Go, and
  what to use in place of Rust's enums and pattern matching.
- `references/adopting.md` — introducing this into code that was not written
  this way, and the smells that say a machine has drifted.
