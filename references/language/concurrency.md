# Concurrency: `<suspends>` and suspension points, `sync`, `race`, `rush`, `branch`, `spawn`, `task`, cancellation, timing with `Sleep` and `GetSecondsSinceEpoch`, the `event` class and the event interfaces

## `<suspends>` and suspension points

- Immediate expressions finish within the current simulation tick; async expressions may suspend and resume in later ticks. Anything async needs `<suspends>`.
- Concurrency is cooperative: a task pauses only at suspension points. Every call to a `<suspends>` function is a suspension point, and so are the entry and the completion of every `sync`, `race`, `rush`, and `branch`. A task's immediate code between two suspension points never interleaves with other tasks, and the task cannot be cancelled until it reaches the next suspension point. Insert `Sleep(0.0)` in a long loop so that other tasks can run and the loop's task can be cancelled.
- `<suspends>` and `<decides>` never combine; a suspending call cannot appear inside a failure context (effects.md).

## Structured expressions: `sync`, `race`, `rush`, `branch`

| Expression | Runs | Completes when | Losers | Value |
|---|---|---|---|---|
| `sync:` | every arm concurrently | all arms finish | none | tuple of arm results, in source order |
| `race:` | every arm concurrently | the first arm finishes | cancelled immediately | the winner's value; type is the common supertype of the arms |
| `rush:` | every arm concurrently | the first arm finishes | keep running until they finish or the enclosing async context ends | the first result |
| `branch:` | its body in the background | immediately | none; the body is cancelled when the enclosing function scope exits (normal end or cancellation) | none |

- All four need `<suspends>` on the enclosing function. Arms are expressions, one per indented line; wrap several steps in `block:`. A `sync` arm may be immediate, in which case it runs to completion at once. A `sync` with fewer than two async arms is rejected. A `sync` can sit inline as an argument: `ProcessData(sync:` with the arms on the following lines and the `)` after them.
- Tag race arms to learn the winner: end each arm with a different number, as in `block { SlowOp(); 1 }`. Then bind the race's result to `WinnerID`, and select the code for the winning arm with `case (WinnerID)`.
- `race` starts its arms in source order and completes as soon as one arm finishes: when an arm finishes without suspending, the arms after it never start.
- `rush` and `branch` may not appear directly in a `loop` or `for` body (unbounded task growth); wrap the expression in a `<suspends>` function and call that from the loop.
- `return` inside a `sync`, `race`, or `rush` arm returns from the enclosing function: the expression is abandoned, started arms run their `defer`s, unstarted arms never run.
- Timeout idiom for a `<suspends>` call `Work()`: use a `race:` whose arms are `block { Work(); true }` and `block { Sleep(5.0); false }`. The race yields the `logic` value `true` when the `Work()` arm finishes first, and the value `false` when the `Sleep(5.0)` arm finishes first.

## `spawn` and `task(t)`

- `spawn{F()}` starts an unstructured task that outlives its creating scope. `spawn` carries `no_rollback`, so it cannot sit in a `<transacts>` body or any failure context (effects.md). The callee must be `<suspends>`. A `<decides>` function cannot be spawned: wrap it in a `<suspends>` function that handles the failure.
- A spawned body runs at once until its first suspension point, and only then does the code after the `spawn` continue. A spawned task can therefore already be awaiting an event when the code after the `spawn` signals it.
- Choose `branch` when losing the work on scope exit is acceptable; choose `spawn` when the work must finish (saving, analytics).
- `spawn{...}` yields `task(t)` where `t` is the callee's return type; `task` lives in `/Verse.org/Concurrency` (modules.md). `task(t)` is `class<abstract><final>(awaitable(t))`. For a task `T`, `T.Await()` suspends until the task completes and returns the task's result; a later call returns the same result at once. A spawned task has no cancel operation yet; when work must be cancellable, run it as a `race` arm or a `branch` instead.
- Task states: active, completed, cancelled. Completed and cancelled are the terminal states, and settled means either of them.
- To wait on several spawned tasks, use a `sync:` with one `Await()` arm per task: `T1.Await()`, `T2.Await()`, and `T3.Await()`. To wait on a spawned task `DataTask` with a timeout, use a `race:` whose arms are `DataTask.Await()` and `Sleep(5.0)`. `DataTask` keeps running when the `Sleep(5.0)` arm wins.

## `defer` and cancellation

- `defer:` blocks run when a cancelled arm or task unwinds, which makes them the place to release resources acquired inside a `race` arm. They cannot suspend, so they cannot call `Sleep`. They may contain a `spawn`. The full rules of `defer` are in control-flow.md.
- Cancellation cascades from a parent task to its child tasks: a losing `race` arm's own child tasks are cancelled too. A spawned task has no parent task, so it keeps running when the task that spawned it is cancelled.

## Timing with `Sleep` and `GetSecondsSinceEpoch`

- `Sleep(Seconds:float)`, from `/Verse.org/Simulation`, suspends for the given duration. `Sleep(0.0)` yields to other tasks and resumes on the next tick, about 33 ms later on the server. `Sleep(Inf)` never completes and ends only through cancellation. End a `race` arm with `Sleep(Inf)` when that arm must never win. `Sleep` with a negative duration completes immediately and does not yield to other tasks. `Sleep` with a positive duration resumes on the first tick at or after the end of that duration, so a sleep shorter than a tick lasts a whole tick. A loop of `Sleep` calls can therefore take longer than the sum of their durations: measure elapsed time with `GetSimulationElapsedTime()`, also from `/Verse.org/Simulation`.
- `GetSecondsSinceEpoch():float` returns Unix time. Every call inside one transaction returns the same value, so the function cannot measure elapsed time within a transaction. A suspension point alone does not change the value: two calls on either side of an `Await()` return the same value when the awaited event is signaled in the same tick. A retried transaction gets a new value.

## The `event` class and the event interfaces

- An `event(t)` is a channel, constructed as `E := event(int){}`. A producer calls `E.Signal(Value)`, and a consumer in a `<suspends>` function receives the value with `Value := E.Await()`. `Signal` resumes every task that was awaiting before the call, in the order they suspended; a task that awaits after the signal waits for the next one. `event()` is the payload-free form: `E.Signal()` takes no argument and `E.Await()` returns the unit value `()` (types.md).
- To await an `event(t)` named `E` with a timeout, use a `race:` whose arms are `block { V := E.Await(); option{V} }` and `block { Sleep(5.0); false }`. Bind the awaited value to `V` before wrapping it in `option{}`: `option{}` is a failure context, so `option{E.Await()}` does not compile. Declare the race's result type as `?t`, as in `Result:?int = race:`. Without the declaration the arms' common supertype is `comparable`, and `?` on the result is rejected.
- `event(t)` implements `signalable(t)` and `listenable(t)`, so `event(t)` has `Signal`, `Await`, and `Subscribe`. `awaitable(t)` has `Await()<suspends>:t`, and `signalable(t)` has `Signal(Val:t):void`.
- `subscribable(t)` has `Subscribe(Callback:type{_(:t):void})<transacts>:cancelable`, and `cancelable.Cancel()<transacts>:void` unsubscribes the callback. `listenable(t)` combines `awaitable(t)` and `subscribable(t)`; device events are `listenable`.
- `MakeProxyListenable(L)` wraps the `listenable(t)` value `L` in a proxy whose `Await()` and `Subscribe()` behave as those of `L` do. A cast cannot turn the proxy back into the class of `L`, so code that holds only the proxy cannot call `Signal`.

## Gotchas
