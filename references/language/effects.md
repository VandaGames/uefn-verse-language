# Effects: families and specifiers, the `no_rollback` default, what each effect permits, effect propagation, effect subtyping, effects on types

## Families and specifiers

| Family | Fundamental effects | Specifiers | Notes |
|---|---|---|---|
| Cardinality | `succeeds` (default), `fails` | `<decides>` = may fail | |
| Heap | `reads`, `writes`, `allocates` | `<reads>`, `<writes>`, `<allocates>` (additive). `<transacts>` = all three (exclusive). `<computes>` = none (exclusive, pure) | |
| Internal | `no_rollback` (default) | None. Writing any heap specifier or `<converges>` clears it | Marks code a failure context cannot roll back (below) |
| Suspension | `suspends` | `<suspends>` | |
| Divergence | `diverges` (default) = may run forever | `<converges>` (exclusive; alone it also means no heap effects) | Not fully implemented. Only `<native>` functions, abstract method declarations, and function type signatures can be `<converges>` for now. |
| Prediction | `dictates` (default) = runs on the server alone | `<predicts>` clears it | Predicted code may also run on a client (predicts.md) |

- A function may carry at most one exclusive specifier (`<converges>`, `<computes>`, `<transacts>`). `<computes><transacts>` and duplicated specifiers are errors.
- `<suspends>` and `<decides>` never combine on one function.
- `<decides>`, `<suspends>`, and `<predicts>` each affect only their own family. No specifier at all means `succeeds` plus `no_rollback`: the function reads, `set`s, and allocates like `<transacts>`. It cannot be rolled back, so no failure context and no `<transacts>` body may call it. `<decides>` alone keeps `no_rollback`, so pair `<decides>` with `<transacts>`, `<reads>`, or `<computes>`.

## What each effect permits

- `<computes>`: may not read, `set`, or declare a `var`, locals included.
- `<reads>`: may read `var`s and mutable fields, never `set`.
- `<writes>`: has no practical use today. Write `<transacts>` for every `set` on a field or a local `var`: a `set` needs `reads`, `writes`, and `allocates` together. A local `var` declaration alone needs `allocates`, so a `<reads>` function cannot hold one.
- `<allocates>`: marks functions that create observably unique values: `<unique>` objects or anything holding mutable fields.
- `<transacts>`: full heap access that can be rolled back.
- `no_rollback`, the unwritten default: the heap access of `<transacts>` without rollback. Every function without a heap specifier and without `<converges>` carries `no_rollback`, even when the function is `<suspends>`. A device's `OnBegin` has no heap specifier and therefore carries `no_rollback`. Code that has `no_rollback` may call a function with any heap specifier or with none, but may itself be called only from code that also has `no_rollback`.
- `<suspends>`: may `Sleep` and call other `<suspends>` functions; may also use `sync`, `race`, `rush`, and `branch`.
- `<decides>`: the whole body is a failure context; callers use `[]` instead of `()`.

## Effect propagation

- Effects propagate up the call chain: a function must declare at least the effects of every function it calls, except where a construct below hides the effect. A `<computes>` function therefore cannot call a `<reads>` or `<transacts>` one, and a `<transacts>` function cannot call a `no_rollback` function.
- A `<suspends>` function may call a `<decides>` function inside a failure context with `[]` (`if (ValidateInput[V]) { DoAsyncWork() }`), but a `<suspends>` call cannot itself sit inside a failure context: `if (V := AsyncOp()?)` is an error. Bind the result of the `<suspends>` call first, `X := AsyncOp()`, then test `if (V := X?)`.
- The failure contexts that handle a failure hide `fails` from the enclosing function; the ones that propagate it do not (failure.md lists both).
- `spawn{}` hides `suspends` and carries `no_rollback`.
- A `dictate` block hides `dictates`: inside a `<predicts>` function, the block may call functions that carry `dictates` (predicts.md).
- `defer` blocks may not suspend or fail; `<transacts>` work inside them is fine (control-flow.md).

## Effect subtyping

- Fewer effects is a subtype: `<computes>` <: `<reads>` <: `<transacts>` <: no heap specifier (`no_rollback`); a non-failable function fits a `<decides>` slot; a non-suspending function fits a `<suspends>` slot.
- A value never fits a type with fewer effects than its own: a `<computes><decides>` function does not fit `type{_(:int)<computes>:int}`.
- Selecting between functions joins their effects. When `FailableFn` is `<computes><decides>` and `PureFn` is `<computes>`, `if (C?) then FailableFn else PureFn` has the effects `<computes><decides>`. `<computes><decides>` with `<transacts>` joins to `<decides><transacts>`.
- Function parameters therefore accept any function with at most the declared effects: `Transform(:int)<transacts><decides>:int` accepts pure, failable, and transactional callbacks.

## Effects on types

- Classes, structs, and interfaces take effect specifiers that govern construction: `vector3 := struct<computes>`, `monster := class<unique><allocates>`. The allowed specifiers are `<computes>`, `<transacts>`, `<reads>`, `<writes>`, and `<allocates>`. A struct also takes `<predicts>` (predicts.md). With no effect specifier, a class or a struct is `<transacts>`, so a `<computes>` or `<reads>` function cannot construct it.
- Field defaults and class `block:` clauses may not exceed the type's effects: a `block:` that `set`s a field needs a `class<transacts>` (the default). Classes and structs are never `no_rollback`: construction can be rolled back, so a class `block:` clause cannot call a `no_rollback` function. Field defaults may call only converging functions, so any user-defined function in a field default is currently an error (classes-interfaces.md).
- A class implementing an interface with construction effects needs at least those effects (`class<computes>(transacting_interface)` is an error); an interface's field defaults obey the interface's effects.

## Gotchas
