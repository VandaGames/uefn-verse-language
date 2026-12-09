---
name: uefn-verse-language
description: Verse language reference for writing, reviewing, or debugging Verse code in UEFN (.verse files). Use this skill whenever a task touches Verse syntax, effects such as <suspends> or <transacts>, failure contexts, options, data structures, classes, concurrency, modules, or Verse compiler errors. Use this skill even when the user does not say "Verse" and even for small edits. It covers the language, not the Fortnite and Unreal Engine APIs.
---

# UEFN Verse language

This skill is a terse reference to the Verse language for someone already familiar with Verse in UEFN. This file carries the top gotchas and an index. `references/` carries the detail. Before any non-trivial work on Verse code, read the relevant references. This file's Top gotchas and the `## Gotchas` section of each reference file highlight non-obvious or frequent mistakes.

All creator-written Verse currently runs on the server, which is authoritative.

"The Book" in the references is the Book of Verse, `https://verselang.github.io/book/`. API signatures are in the digests that UEFN generates: the `*.digest.verse` files under `C:\Users\<user>\AppData\Local\UnrealEditorFortnite\Saved\VerseProject\`.

## Top gotchas

- Calling a `<decides>` function with `()` is an error; use `[]` inside a failure context.
- `var X := 0` is an error. `var` needs an explicit type, and so does every module-scope constant (language/modules.md) and every class field, `var` or not.
- `if (C): A` on one line is a parse error: a colon block starts on the next line; write `if (C) { A }`, `if (C) then A`, or `if (C). A`.
- Identifier bindings inside `and`, `or`, `not` do not escape; use comma-separated conditions or a multi-line `if:`.
- `(A, B) := Pair` is an error: tuples destructure only in parameter lists; index with `Pair(0)`.
- An `if` without `else` yields `void`; an `if` used as a value needs an `else`.
- A successful comparison yields its left operand, not the value `true`; use `logic{...}` for a `logic` value.
- No implicit conversions: `0 = 0.0` and `"5" = 5` compile and fail at runtime; `1 < 2.0` and `1 + 2.0` do not compile. Convert an `int` to a `float` with `N * 1.0`.
- `"{Flag}"` on a `logic` does not compile: `ToString` is built in for `int`, `float`, `char`, and `string`. Write `if (Flag?) then "true" else "false"`, or define `ToString(X:my_type):string` for a type of your own (language/primitives.md).
- `int / int` is failable and yields `rational`. `Floor(R)` on a rational never fails; `Floor[F]` on a float is failable.
- `set A[I] = V` fails past the end of an array, and `set M[K] += 1` fails for an absent map key. Both are failable expressions.
- Struct fields can be `set` only on a `struct<computes>` held in a `var`. Otherwise, a new struct must be made.
- `set` needs `<transacts>`: a `set` in a `<reads><writes>` function is an error. A local `var` needs `<allocates>`, so a `<computes>` or `<reads>` function cannot hold one.
- A function with no heap specifier is `no_rollback`: it cannot be called from any failure context or `<transacts>` body, so a bare `<decides>` function cannot be called from `if` at all. A function that is called from a failure context or a `<transacts>` body needs `<transacts>` or a narrower specifier (language/effects.md).
- `spawn` is `no_rollback`: call it from a function with no heap specifier.
- `Print` is `<transacts>`: a `<computes>` or `<reads>` helper cannot call it; a `log` instance's `Print` is `<computes>`.
- No shadowing is allowed anywhere, not even with `(local:)`, which only separates a local from a same-named module or class member.
- A `<suspends>` call cannot sit inside an `if` condition or any failure context. `<suspends>` and `<decides>` never combine.
- Field defaults can read another field only when that field is `<final>` and declared earlier in the same class or interface, and they can call only converging functions: `Abs`, natives marked `<converges>`, and archetype constructions. Initialize a field in a class `block:` clause or in a constructor when the field's value depends on another field that a default cannot read or on a function that is not converging. A class `block:` clause has `Self` but can only `set` a `var` field. A constructor has no `Self`, but a field that the constructor initializes can stay immutable.
- An override may drop effects, widen a parameter type, or narrow the return type: never the reverse. It has no additional access specifier.
- Class `block:` clauses run in declaration order after every field is initialized, archetype values included.
- `if (not Op[]) { Handle() }` rolls back `Op`'s effects when `Op` succeeds; use `if (Op[]) {} else { Handle() }` to preserve effects.
- `break` works only inside `loop`, never `for`; there is no `continue`. Filter in the `for` header in place of `continue`, and `return` from a helper function in place of `break` in a `for`.
- `defer` does not run when its scope fails and rolls back, and `defer` cannot suspend.
- `rush` and `branch` may not sit directly in a `loop` or `for` body. `branch` work is cancelled when the enclosing function exits; `spawn` work outlives the enclosing function.
- `event.Signal` resumes only the tasks already awaiting; a later `Await` waits for the next signal.
- Module-scope `var` must be a `weak_map`.
- `using { /Path }` goes at file or module level only, with the `using` for a parent module before the one for its nested child; `using{Var}` on a local is a different construct (language/modules.md).
- Default visibility is `<internal>`: a definition is visible only in its own module and in the modules nested in that module. Any other module needs `<public>` on the definition, or a `<scoped{...}>` grant that names that module (language/access.md).
- `<localizes>` messages need `:message` and a literal right-hand side, and live at module scope or as class fields, never inside a function.
- `class<persistable>` needs `<final>` and cannot have `var` fields, `<unique>`, a parent class, or an interface.
- Trailing commas in archetypes and float literals written `1.` are errors. Mixed `,` and `;` in one `array{}` compile and change the elements: `array{1, 2; 3}` holds the tuple `(1, 2)` and `3`.
- A new round restarts Verse: device and component state and `weak_map(session, t)` entries are gone; only persistent `weak_map(player, t)` data survives.

## References

| File | Read when |
|---|---|
| `references/language/access.md` | Visibility levels, scoped access, split read and write access, annotations, localization and `<localizes>`. |
| `references/language/classes-interfaces.md` | Fields and archetype construction, initialization and `block:` clauses, inheritance and `super`, constructor functions, member shadowing and qualified member names, parametric classes and interfaces, class specifiers, interfaces. |
| `references/language/concurrency.md` | `<suspends>` and suspension points, `sync`, `race`, `rush`, `branch`, `spawn`, `task`, cancellation, timing with `Sleep` and `GetSecondsSinceEpoch`, the `event` class and the event interfaces. |
| `references/language/containers.md` | Option, tuple, array and its methods, map, `weak_map`. |
| `references/language/control-flow.md` | Blocks, `if`, `case` and enum exhaustiveness, `loop` and `break`, `for` and ranges, generators, `first`, `return`, `defer`, `profile`. |
| `references/language/effects.md` | Effect families and specifiers, the `no_rollback` default, what each effect permits, effect propagation, effect subtyping, effects on types. |
| `references/language/expressions.md` | Everything is an expression, literals and strings, identifiers, grouping and tuples, calls and construction, binding and `set`, operators and precedence, separators, colon blocks and one-line forms, comments. |
| `references/language/failure.md` | Failable expressions and `<decides>` bodies, failure contexts, speculative execution, options in failure contexts, `<decides>` returning an option, casts in failure contexts, validation chains and first-success `or`, runtime errors and `Err`. |
| `references/language/functions.md` | Declaration and parameters, tuples as arguments, extension methods, function values and types, parametric functions, overloading and distinctness, operator overloading. |
| `references/language/modules.md` | Folders as modules and definition order, inline modules and module bodies, paths, `using` and `import`, qualification and `(local:)`, `using` on a local, module-scope variables and constants. |
| `references/language/mutability.md` | `var` and `set` rules, value versus reference semantics, updating collections, shadowing. |
| `references/language/persistable.md` | Persistent `weak_map(player, t)`, what persists, schema compatibility, missing-entry defaults and entry updates, entry size limit, Persistence Behavior testing. |
| `references/language/primitives.md` | Intrinsics, `int`, `rational`, `float`, math functions, `logic`, `char`, `char32`, `string`, `ToString` and `ToDiagnostic`. |
| `references/language/structs-enums.md` | Struct and enum declaration, parametric structs, open and closed enums, enum value qualification. |
| `references/language/types.md` | Subtyping and variance, conversions, `any`, casts, `where` clauses, refinement types, `comparable`, `void` and the `true` type, `false` and the empty tuple, type aliases, `type` and metatypes. |
