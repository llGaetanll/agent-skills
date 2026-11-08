# Adopting this in existing code

Code that was not written this way can be moved onto it incrementally. What
does not work is adopting half of it: a machine that still reads a clock, or
that emits as it handles, gets the cost and none of the payoff.

## Order of operations

1. **Name the alphabet first.** Write the event and action types before moving
   any logic. Most of the design happens here: if an event needs a type from a
   dependency, the edge mapping is missing (rule 9); if an action is "call this
   function", it is probably a rule that belongs inside.
2. **Pull the IO out into plain functions.** Run the command, parse the output,
   return your own types. No decisions. These become testable on their own
   immediately, which is usually the first thing that pays off.
3. **Move rules in one group at a time.** Take one event group — the UI, say —
   and give the machine the state and rules that group touches. Leave the rest
   where it is, driven by the old path, until its turn comes.
4. **Make the clock an event last.** It is the most invasive change and the one
   that unlocks replay, so it is worth doing deliberately rather than halfway:
   every `now()` call inside the machine becomes a read of a stored field, and
   the runtime starts ticking.
5. **Then the logging and the harness.** Both are cheap once the shape is right,
   and neither can be retrofitted onto a machine that still does IO.

## Smells that say a machine has drifted

- A field whose value could be recomputed from other fields (rule 3). It will
  eventually disagree with them.
- A boolean per thing where one optional id would do (rule 4).
- `handle_*` pushing onto a `pending_actions` field. That is an outbox, and the
  decisions are still being made one event at a time.
- A public setter, or a test reaching into a field. Both say an accessor or an
  event is missing.
- A runtime with an `if` in it that is about program behaviour rather than about
  how to do the IO (rule 8). "Only send this if it has been a minute" in the
  runtime is a rule in the wrong half.
- A clock read, a random number, or an env var read inside the machine (rule 2).
  Each one is a replay that will not land.
- An event or action carrying a library type (rule 9).
- A test that constructs state directly instead of driving it with events. It
  asserts on a state the program cannot actually reach.
- A sub-machine handling events itself rather than being routed to (rule 7).
- One `events.rs` holding every group. Split by group before it becomes the
  file nobody opens.

## When not to do this

The design earns its keep when state interacts: several inputs, ordering that
matters, rules about time, bugs that are hard to reproduce. A pure
transformation — parse this, format that, compute a number — is already
deterministic and testable, and wrapping it in an event loop adds ceremony for
nothing. The question to ask is whether two things arriving in a different order
could produce a different result. If they could, build the machine.
