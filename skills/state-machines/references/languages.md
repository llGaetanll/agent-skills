# The same shape in other languages

The design needs four things from a language: a closed set of event and action
variants, a way to dispatch over them exhaustively, private fields, and a way to
express an expectation as a predicate rather than a value. Everything else is
local idiom.

## TypeScript

Discriminated unions are the natural fit, and the compiler will check
exhaustiveness if every branch returns and the default case is typed `never`.

```ts
type Event =
  | { from: "ui"; ui: EventUi }
  | { from: "clock"; clock: EventClock }
  | { from: "probe"; probe: EventProbe };

type Action =
  | { to: "ui"; ui: ActionUi }
  | { to: "probe"; probe: ActionProbe };

class Machine {
  #now: number = 0;
  #lastSampled: number = 0;

  handleEvents(events: readonly Event[]): void {
    for (const e of events) this.#handleEvent(e);
  }

  emitActions(out: Action[]): void { … }
}
```

Use `#private` fields, not `private` — rule 1 wants the field unreachable, not
merely discouraged. Keep the state class free of `async`: if a method is
`async`, IO has got in.

The test harness is a function rather than a macro:

```ts
evaluate(machine, [
  { events: [started()], expect: [isSample("wifi"), isRender] },
  { events: [toggle("wifi"), toggle("bt")], expect: [isRender] },
]);
```

Each expectation is a predicate `(a: Action) => boolean`, which is the
TypeScript stand-in for a pattern. Give each predicate a `name` so a failure can
print it. Keep the properties that matter: batching is explicit, the count is
checked before the predicates, and the failure message names the batch index,
the position, the predicate and the value that arrived.

The two forms `testing.md` adds to the pattern also have stand-ins, and they
matter for the same reason — they keep an assertion on a value attached to the
action that carried it instead of loose at the foot of the test. Pinning is a
predicate comparing a serialization of the action to a string written by hand;
binding is an expectation that carries a callback run once the predicate passes,
which asserts on the part of the action the test is about.

## Python

Frozen dataclasses in a union, matched with `match`:

```python
@dataclass(frozen=True)
class Tick:
    now: float

Event = Tick | MenuToggled | SnapshotArrived

class Machine:
    def handle_events(self, events: Sequence[Event]) -> None:
        for e in events:
            self._handle_event(e)

    def emit_actions(self, out: list[Action]) -> None: ...
```

`frozen=True` matters: an event that can be mutated after the fact is not a
recording. Underscore-prefixed fields are the available approximation of rule 1;
back them with properties where it is worth enforcing. Avoid `Enum` for the
alphabet unless a variant carries no payload — a dataclass per variant keeps the
payloads typed.

For the harness, expectations are predicates or `match`-based functions. The
batching helper is twenty lines and worth writing once per project.

## Go

No sum types, so the alphabet is an interface with a marker method, and dispatch
is a type switch:

```go
type Event interface{ isEvent() }

type EventTick struct{ Now time.Time }
func (EventTick) isEvent() {}
```

The unexported marker method is what closes the set to the package — that is the
closest Go gets to an enum, and it is enough. The type switch loses
exhaustiveness checking, so add a `default` that reports an unhandled event
rather than ignoring it. Keep the machine out of goroutines and channels
entirely: the runtime owns those, and the machine is called from one place.

## What to check in any language

- The machine cannot be constructed with a clock, a socket, or a client handle
  in it. If the constructor takes one, a rule is about to read it.
- No `async`/`await`, no threads, no channels inside the machine.
- Fields are unreachable from outside, not merely conventionally private.
- Events are immutable once constructed.
- The handle and emit steps are separate calls, and handling emits nothing.
- The alphabet names only your own types and primitives (rule 9).
