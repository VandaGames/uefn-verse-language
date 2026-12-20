# Failure: failable expressions and `<decides>` bodies, failure contexts, speculative execution, options in failure contexts, `<decides>` returning an option, casts in failure contexts, validation chains and first-success `or`, runtime errors and `Err`

## Failable expressions and `<decides>` bodies

- An expression either succeeds with a value or fails with no value; failure is control flow, not an error. Array index, map lookup, comparisons, int division, `X?`, and `<decides>` functions can all fail.
- `?` applies to `logic` and to options only: `Flag?` succeeds when the flag is `true`, `Opt?` unwraps a non-empty option, and both fail otherwise. Any other operand is an error.
- A `<decides>` function's whole body is a failure context. Each line of the body is a condition that must succeed, and the last expression is the function's result.
- Comparisons yield their left operand (expressions.md), so `Value >= Lo and Value <= Hi` as the body of a `<decides><transacts>:int` function returns `Value`.

## Failure contexts

Failable expressions may only appear in a failure context, of which there are two kinds:
- Contexts that handle the failure, so the enclosing function needs no `<decides>`: an `if` condition, `for` and `first` clauses, `option{...}` and `logic{...}`, and `or` with a right operand that cannot fail. Failure in an `if` condition takes the `else` branch, and a failing `for` or `first` clause skips the iteration. Failure in `option{...}` or `logic{...}` gives the value `false`. `Player := FindPlayer[Name] or GetDefaultPlayer()` is legal in a non-failable function.
- `logic{Expr}` turns success into the value `true` and failure into the value `false`. The inner expression of `logic{Expr}` must be failable: `logic{0}` and `logic{}` are errors, and `logic{false?}` is fine.
- Contexts that permit failable operands and pass the failure on: a `<decides>` function body, the operands of `not` and `and`, `or` with a failable right operand, and `first` itself. `first` fails when no iteration succeeds.
- Inside a `<decides>` function every nested body belongs to the failure context, so `false?` in a `case` arm or an `if` branch fails the whole function.
- A `<suspends>` call cannot appear inside any failure context. `<suspends>` never combines with `<decides>` (effects.md).
- A failure context also rejects `no_rollback` code: a function with no explicit heap specifier, `<decides>` alone included, cannot be called inside one (effects.md).

## Speculative execution

- Inside a failure context every mutation is provisional and is rolled back if the context fails: `set PlayerGold -= Cost` followed by `PlayerGold >= 0` undoes the subtraction on failure.
- `not not Expr` succeeds when `Expr` would succeed, but rolls back the effects of `Expr`.

## Options in failure contexts

- The option type, its literal forms, and `option{Failable[]}` are in containers.md.
- Unwrap with `X?` only in a failure context. Options nest (`??int`), and each `?` unwraps one layer.
- `Opt?.Field` and `Opt?.Method()` short-circuit when `Opt` is empty. Chains such as `Head?.Next?.Value` fail if any link is empty.
- Default with `or`: `Value := MaybeValue? or 42`; `Primary? or Secondary? or Default`.
- Compare payloads after unwrapping: `Opt? = Regular`. `Opt = false` tests emptiness, since the empty option is the value `false`. `Opt = 42` always fails, although it compiles because both sides are `comparable` (expressions.md).
- Optional tuple indexing: `MaybePair?(0)` unwraps and indexes in one step.

## `<decides>` returning an option

A `<decides>` function returning `?t` separates "could not complete" (the call fails) from "completed with no result" (returns the value `false`). Example: `FindEligiblePlayer(Name:string)<decides><transacts>:?player`; a call site tests for a failed call and for an empty option at once with `if (P := FindEligiblePlayer[Name]?)`.

## Casts in failure contexts

- A dynamic cast is a failable call: `physics_component[Comp]` succeeds with the narrowed type or fails. What can be cast, and when `<castable>` is needed, are in types.md.
- Type dispatch: `if (P := physics_component[C]) { ... } else if (R := render_component[C]) { ... }`.

## Validation chains and first-success `or`

- Validation chain: one failable expression per line in a `<decides>` function; the first failing expression fails the whole function.
- First success: `PrimaryWeapon[] or SecondaryWeapon[] or DefaultWeapon?`, tried in order.
- Transaction: a `<decides>` function with several mutating calls then a final validation.
- Composition: a `<decides>` function calling another passes failure on automatically.

## Runtime errors: `Err`

- `Err("message")` raises an unrecoverable runtime error: it unwinds the whole call stack, bypasses failure handling, cannot be caught, and ends every task of the device or component that raised it, spawned tasks included. An `Err` inside a spawned task also ends the task that spawned it, although the Book says that only the spawned task terminates. When a task of one device calls a method of another device and that method spawns the task that calls `Err`, the task that called the method ends, and the other device's tasks go on. The changes that the task calling `Err` made since its last suspension point are rolled back. The rest of the island's Verse keeps running.
- The signature is `Err(Message:string)<computes><predicts>:false`. The bottom return type (types.md) lets a call fit any type context, such as the `else` branch of an `if` used as a value. Reserve `Err` for broken invariants; expected outcomes use failure.
- Epic's documentation says the runtime raises the same kind of error on its own for an infinite loop, too much memory, integer overflow, or infinite recursion.

## Gotchas
