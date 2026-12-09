# Control flow: blocks, `if`, `case` and enum exhaustiveness, `loop` and `break`, `for` and ranges, generators, `first`, `return`, `defer`, `profile`

## Blocks

- A block groups expressions into one expression and one scope: its value is its last expression, and bindings made inside are gone after it. Every keyword body in this file is a block, written indented after `:`, braced `{ }`, or dotted `. Expr` (expressions.md).
- `block` makes a standalone block: indented after `block:` (never on the same line, expressions.md) or braced `block { Expr1; Expr2 }`. Bare braces make a standalone block, `Result := { A; B }`.

## `if`

- `if (A, B := C[], D > 0):` runs the body when every comma-separated condition succeeds, in order, with earlier bindings usable by later conditions. `else if` chains are allowed. The multi-line form is `if:` with one condition per line, followed by `then:` and `else:`.
- The condition must contain at least one failable expression (`if (1 + 1)` or an empty condition is an error).
- Effects performed inside a failed condition are rolled back (speculative execution, failure.md). Bindings from the condition are visible in `then`, not in `else`, and gone after the `if`.
- As a value: `Damage := if (Crit?) then Base * 2 else Base`. The type of the `if` is the common supertype of its branch types, and unrelated branch types give `any`. Every branch must produce a value when the `if` is used as a value, and an `if` without `else` yields `void`.
- Failure-only handling: write `if (Op[]) {} else { HandleFailure() }`, or `Result := logic{Op[]}` then `if (not Result?)`. `if (not Op[])` is wrong when `Op` has effects: on success, `not` fails and rolls `Op` back.

## `case` and enum exhaustiveness

- `case (V):` takes one `Pattern => Expr` arm per indented line, or arms in braces with commas; an arm body may be an indented block under `Pattern =>`. `_` is the wildcard. `case` works on `int`, `logic`, `char`, `string`, enums, and refinement types.
- Enum exhaustiveness: a closed enum with every value listed needs no wildcard (adding one warns as unreachable). Partial coverage of a closed enum needs a wildcard or a `<decides>` context (unmatched values fail). Open enums always need a wildcard or a `<decides>` context.
- Duplicate patterns and patterns after `_` are errors. `@ignore_unreachable` before a duplicate pattern suppresses the error for that pattern only, and before the `_` arm of a closed enum with every value listed it suppresses the unreachable warning. The attribute does not suppress the error for a pattern after a `_` arm that can be reached, whether it stands before that pattern or before `_`.

## `loop` and `break`

- `loop:` repeats until `break`. Its type is `true`, which reads as `void` (types.md). `break` has the bottom type, so it fits any type context: `set B = if (B > X) { break } else { 2 * B }`. It exits the innermost `loop` only and must be a whole expression in a block (`{ break }` or its own line), never an operand. The loop must contain at least one expression other than `break`.

## `for` and ranges

- `for (X : Xs) { Body }` iterates arrays, maps, strings, and ranges. Iterating a map gives its values or its `K -> V` pairs, and iterating a string gives its chars. `I -> X` also binds the array index.
- Ranges `A..B` are int-only, inclusive at both ends, and bound to the iteration variable with `:=` (`for (I := 0..Count)`). They ascend by one and never descend or stride: `5..1` is empty, not a countdown, though both bounds are still evaluated, left first. Derive a countdown from an ascending range, `for (I := 0..N) { Use(N - I) }`.
- Clauses after the source are filters and bindings: `for (X := 1..5, X <> 2, Y := X * 2, Y < 10) { Y }`. Every filter must be failable; a failing clause skips that iteration. `;` and `,` both separate clauses. Bindings may use earlier ones, and `var` is not allowed in a clause. No clause can rebind the iteration variable (mutability.md).
- Two sources nest into a cartesian product: `for (X := 1..3, Y := 1..3)`. A failable filter or a failable binding may come before the first source, and a binding there is visible to the source: `for (N := GetCount[], I := 1..N) { I }`. When such a clause fails, the source is never evaluated and the `for` yields an empty array.
- A `for` needs no source. With only failable clauses, its body runs at most once and the `for` yields an empty or one-element array: `for (V := Opt?) { V }`.
- The `for` value is the array of body values from the successful iterations, so `for` doubles as map and filter: `Names := for (P : Players) { P.Name }`, `Elite := for (E : Enemies, L := GetLevel[E], L >= 10) { E }`.
- Alternate forms: multi-line `for:` with the clauses on separate lines and the body under `do:`; dotted `for (V : Values). DoSomething(V)`.
- A `for` has no `continue` (filter in the header or use `if` in the body) and no `break` (use `first`, or `return` from an enclosing function).
- Ranges are not values and are legal only as a `for` or `first` clause: `MyRange := 1..10`, `F(1..10)`, `array{1..10}`, and `(1..10).Length` are all errors.

## Generators

- A `generator(t)`, the return type of some API queries, is consumed by `for` and `first` with the usual clause syntax. It is not an array: it has no `Length` and no indexing, so collect it with `for (X : Gen) { X }` when the results are needed more than once.

## `first`

- `first (X : Xs; Pred[X]) { Body }` takes the same clause syntax as `for` but stops at the first iteration that reaches the body. It yields that body's value, which need not be the iteration variable: `IndexOf(A:[]int, T:int)<decides><transacts>:int = first (I -> V : A, V = T). I`.
- `first` fails when no iteration succeeds, so it needs a failure context: `if (Idx := first (...). I)`, or `option{first (...)}`. The forms of `first` are the `first:` form with `do:`, the braced form, and the dotted form.

## `return`

- `return Value` exits early; in a `void` function a bare `return` does the same. The last expression is the implicit result when no `return` runs.
- Inside a failure context `return` is an error, except in a `<decides>` body, where `return` may only be the final expression. In a non-failable function, `return` inside `if` or `for` bodies gives an early exit while the fall-through supplies a default: `for (Retry := 1..Max) { if (R := Attempt[Retry]) { return R } }` followed by `"Failed"`. Inside `race`, `sync`, or `rush` arms it returns from the enclosing function (concurrency.md). It is rejected inside a `spawn` or `branch` body, a class `block:` clause, and a `block:` clause of an archetype.

## `defer`

- `defer:` schedules its block to run when the directly enclosing scope exits: a function body, the taken `if` branch, `block`, `case` arms, the operand of `not`, the left operand of `or`, the whole of an `and` expression, `option{}`, `logic{}`, archetype bodies, `race`/`rush` arms, `branch`/`spawn` bodies, each `for` iteration, and each `loop` iteration (including on `break`).
- Runs on normal exit, on `return`, and during async cancellation. Does not run when the scope fails and rolls back: the `defer` registration is undone with everything else.
- Multiple defers run last-in first-out.
- Restrictions: not empty, not usable as a value, no `return` or `break` inside, its expressions cannot fail, and it cannot suspend (it may `spawn`).

## `profile`

`profile("Tag"):` over an indented body logs the body's execution time and yields its value unchanged.

## Gotchas

- An `if` condition and the left operand of `or` reject a `first` with no failable clause as an expression that cannot fail, while a body that is not a failure context rejects the same `first` as failable. Put it in `option{}` or in a `<decides>` function, or give it a failable clause.
