# A starter runtime

The bones of an async runtime for a machine, in Rust on tokio. Start a new
program from this and fill in the performers. Nothing in it decides anything:
every branch is either collecting events, handing them over, or carrying out
an action.

```rust
use futures::FutureExt;
use futures::StreamExt;
use futures::stream::FuturesUnordered;
use tokio::signal::unix::SignalKind;
use tokio::sync::mpsc;
use tokio::sync::mpsc::UnboundedSender;

const BUILD_SHA: &str = env!("BUILD_SHA");

type Thunk<T> = std::pin::Pin<Box<dyn Future<Output = T>>>;

pub struct RuntimeDaemon {
    client: NetClient,
    futures: FuturesUnordered<Thunk<Result<Event, RuntimeError>>>,
}

impl RuntimeDaemon {
    pub async fn run() -> Result<(), RuntimeError> {
        let (term_tx, mut term_rx) = mpsc::unbounded_channel();
        spawn_term_signal_listener(term_tx)?;

        let mut runtime = RuntimeDaemon {
            client: NetClient::new(),
            futures: FuturesUnordered::new(),
        };
        let mut machine = MachineDaemon::default();
        let mut events = Vec::new();
        let mut actions = Vec::new();
        let mut iter_id: u64 = 0;

        loop {
            tokio::select! {
                Some(event) = term_rx.recv() => events.push(Event::FromTerminal { event }),
                Some(result) = runtime.futures.next() => events.push(result?),
            }

            while let Ok(event) = term_rx.try_recv() {
                events.push(Event::FromTerminal { event });
            }

            while let Some(Some(result)) = runtime.futures.next().now_or_never() {
                events.push(result?);
            }

            if events.is_empty() {
                continue;
            }

            iter_id += 1;
            tracing::trace!(sha = BUILD_SHA, id = iter_id, n = events.len(), "-> {events:?}");
            machine.handle_events(&events);
            events.clear();

            machine.emit_actions(&mut actions);
            tracing::trace!(sha = BUILD_SHA, id = iter_id, n = actions.len(), "<- {actions:?}");
            runtime.perform_actions(&actions);
            actions.clear();

            if machine.stopped() {
                break;
            }
        }

        tracing::info!(sha = BUILD_SHA, in_flight = runtime.futures.len(), "stopped");

        Ok(())
    }

    fn perform_actions(&mut self, actions: &[Action]) {
        for action in actions {
            self.perform_action(action);
        }
    }

    fn perform_action(&mut self, action: &Action) {
        match action {
            Action::ToNet { request_id, action } => self.perform_action_net(*request_id, action),
        }
    }

    fn perform_action_net(&mut self, request_id: RequestIdNet, action: &ActionNet) {
        match action {
            ActionNet::Fetch { url } => {
                let client = self.client.clone();
                let url = url.clone();

                self.futures.push(Box::pin(async move {
                    let event = match client.get(&url).await {
                        Ok(body) => EventNet::Fetched { body },
                        Err(e) => EventNet::Failed { reason: e.to_string() },
                    };

                    Ok(Event::FromNet { request_id, event })
                }));
            }
        }
    }
}

fn spawn_term_signal_listener(term_tx: UnboundedSender<EventTerminal>) -> Result<(), RuntimeError> {
    let mut sigint = tokio::signal::unix::signal(SignalKind::interrupt())?;
    let mut sigterm = tokio::signal::unix::signal(SignalKind::terminate())?;

    tokio::spawn(async move {
        loop {
            let event = tokio::select! {
                _ = sigint.recv() => EventTerminal::SigInt,
                _ = sigterm.recv() => EventTerminal::SigTerm,
            };

            if term_tx.send(event).is_err() {
                break;
            }
        }
    });

    Ok(())
}

#[derive(Debug, thiserror::Error)]
pub enum RuntimeError {
    #[error("io: {0}")]
    Io(#[from] std::io::Error),
}
```

`NetClient`, `ToNet` and `perform_action_net` stand in for whatever the program
talks to; the rest is the same in every program.

## Why it is shaped this way

**One loop, inline in `run`.** The turn is the program, so it is read in one
place rather than split across helpers. `run` is the only public function.

**Every in-flight call is a thunk in one `FuturesUnordered`.** A performer
never awaits: it pushes a boxed future and returns, so a turn carries out every
action at once and the loop is back to waiting immediately. The futures are
polled on the loop's own task rather than spawned, so they need no `Send`, can
hold an `Rc` or a client that is not thread-safe, and there is no join error to handle
— a thunk that panics takes the process down, which is the honest outcome.
The cost is that a thunk must not burn CPU; anything heavy goes to
`spawn_blocking` inside it.

**A thunk resolves to the event that answers it, request ID and all.** The
performer captures the ID and the thunk echoes it, so the machine can match the
answer to the question.

**Failures the machine decides about are events.** A refused request, a
timeout, a 429 — retry and backoff are rules, so the thunk turns the library's
error into the program's own variant (`EventNet::Failed`) and returns `Ok`.
Mapping it at the edge also keeps foreign error types out of the alphabet
(rule 9).

**`RuntimeError` means the runtime cannot go on.** A signal handler that will
not install, a listener that will not bind. It is a `thiserror` enum, `run`
returns it, and `?` anywhere in the loop is how the program ends on one. If a
failure is something the machine could react to, it is not a `RuntimeError`.

**Signals come in on their own channel.** `term_tx` and `term_rx` carry
terminal events and nothing else; the listener is a spawned task that only
translates a signal into an `EventTerminal`. Another input that arrives unasked
(a socket accepting connections, a file watcher) gets a channel of its own and
an arm in the `select!`.

**The top of the loop collects a batch.** Wait for the first thing to happen,
then take everything else that is already ready — `try_recv` on each channel,
`now_or_never` on the futures — so events that land together are one turn
(see [Handle everything, then decide once](../SKILL.md#handle-everything-then-decide-once)).
An empty batch is `continue`, not a turn.

**Two log lines per turn, `->` and `<-`, sharing an id.** See `logging.md`.

**The machine says when to stop.** `stopped()` is a read-only getter, asked at
the bottom of every turn, and the only way out of the loop apart from a
`RuntimeError`. There is no shutdown action: stopping is the machine's state,
not a request to the runtime. A machine that must drain in-flight work first
holds a `Stopping` phase until it has, and only then reports `stopped()`.
