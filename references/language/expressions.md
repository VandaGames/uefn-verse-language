# Expressions: everything is an expression, literals and strings, identifiers, grouping and tuples, calls and construction, binding and `set`, operators and precedence, separators, colon blocks and one-line forms, comments

## Everything is an expression

- No statements: `if`, `for`, `loop`, `case`, `block`, `set`, and `var` declarations all yield values (control-flow.md; mutability.md for `set` and `var`). An `if` yields its taken branch and is `void` without `else`. `for` yields the array of body values, and `loop` yields `void`. `case` yields the matched arm. `set X = V` yields `V`, and `var Y:int = 42` yields `42`.

## Literals and strings

| Kind | Forms | Notes |
|---|---|---|
| int | `42`, `-17`, `0xFF` | Must fit signed 64-bit; the runtime type is wider (primitives.md). |
| float | `3.14`, `1.0e10`, `2.5e+3`, `12.34f64` | Must contain a decimal point: `1` is an int and `1.` is a parse error. Always 64-bit; `f64` suffix optional. An out-of-range literal is an error. |
| char | `'a'`, `'\t'`, `0o61` | One UTF-8 code unit (primitives.md). `0oXX` takes two hex digits despite the `o` (`0o61` is `'a'`). |
| char32 | `'é'`, `'😀'`, `0u1f600` | One Unicode code point. Any non-ASCII character literal is `char32`, never `char`. |
| string | `"Hi {Name}"` | Alias for `[]char`; see below. |
| logic | `true`, `false` | |
| path | `/Verse.org/Verse`, `/user@example.com/MyModule` | Starts with `/`. Labels use letters, digits, `.`, and `-`. `@` marks a personal namespace. |

Char and string literals accept these escapes: `\t \n \r \" \' \\ \{ \} \< \> \& \# \~`.

Strings:
- Interpolation `"{Expr}"` takes any expression, including calls with named arguments: `"{Format(D, ?Decimals := 2)}"`. It calls the `ToString` in scope (primitives.md).
- Multi-line continuation: end a line with `{` and start the next with `}`. The compiler ignores an interpolant that is empty or holds only a comment, while text before the `{` and after the `}` is kept verbatim, spaces included.
- Block comments inside strings are stripped: `"abc<#x#>def"` is `"abcdef"`. The unstable Version 2 of the Verse language keeps the comment in the string, according to Epic's compiler tests. Literal braces need `\{ \}`.
- `"abc" = array{'a', 'b', 'c'}` and `"" = array{}` succeed.

## Identifiers

Identifiers use ASCII letters, digits, and `_`. They start with a letter or `_` and are case-sensitive. A lone `_` is reserved. Context decides whether an identifier names a type, a function, or a value. An identifier may end in a quoted part, which is written in single quotes and may hold punctuation: the function behind the `+` operator is named `operator'+'` (functions.md).

## Grouping and tuples

- Parentheses group, as in `(A + B) * C`. A comma makes a tuple, as in `(X, Y)`. `T(0)` reads an element of a tuple `T` (containers.md).

## Calls and construction

- Call syntax encodes failability (failure contexts in failure.md): `F[]` for a `<decides>` function and `F()` for one that cannot fail, so `F()` on a `<decides>` function is an error. Indexing uses `[]` because it can fail.
- Construction binds fields with `:=`: `point{X := 10, Y := 20}`. Construction has these equivalent forms: braces with commas, braces with semicolons, newline-separated fields inside braces, `point:` followed by one field per line, and a single-field dot form `point . X := 10`. Trailing commas are errors. Archetypes nest.

## Binding and `set`

- `X := 42` is an immutable binding; `:=` is right-associative (`Z := W := 10`).
- With a type annotation both `X:int = 1` and `X:int := 1` work. Without a type annotation only `:=` works; `var` always needs the annotation (mutability.md).
- `set X = V` yields `V` and chains as `set Y = set X = 5`. A `set` path nests to any depth: `set Game.Players[I].Inventory.Items[Slot] = NewItem`. What must be `var` along the `set` path is in mutability.md.
- Compound forms: `+=` works on `int`, `float`, `string`, and arrays. `-=` and `*=` work on `int` and `float`. `/=` works on `float` only, because `int` division is failable. The `set` path is evaluated once: `set Arr[Inc()] += 1` calls `Inc` once.

## Operators and precedence

Tightest binding first:

| Operators | Notes |
|---|---|
| `.` `[]` `()` `{}` `?` | Postfix, left-assoc. |
| unary `+` `-` | Right-assoc. |
| `*` `/` | Left-assoc. |
| binary `+` `-` | Left-assoc. `+` also concatenates strings and arrays. |
| `=` `<>` `<` `<=` `>` `>=` | Failable. A chain checks every adjacent pair. |
| `not` | Right-assoc. `not X = 5` is `not (X = 5)`. |
| `and` | Short-circuit. |
| `or` | Short-circuit. |
| `..` | Range, legal only as a `for` or `first` clause (control-flow.md). |
| `:=`, `set =` | Right-assoc. |

Comparison:
- `<` `<=` `>` `>=` work on two `int`s or two `float`s; mixing them, `1 < 2.0`, is an error. `=` and `<>` work on every `comparable` type: `int`, `float`, `rational`, `logic`, `string`, `char`, `char32`, enums, and `<unique>` classes and `<unique>` interfaces (identity). The `comparable` types also include any array, map, tuple, option, or struct whose parts are all comparable.
- A successful comparison yields its left operand: `X := 0 < 10` binds `X` to `0`. `0 <= V <= 100` checks both pairs and yields `0`.
- Comparing values of different types with `=` compiles when both are `comparable` and generally fails at runtime rather than converting: `0 = 0.0` and `"5" = 5` fail. Two exceptions compare by value across types: `int` against `rational` (`(4 / 2) = 2`, primitives.md) and an array against a tuple (`array{1, 2, 3} = (1, 2, 3)`, types.md).

Logical:
- `not`, `and`, `or` operate on success and failure rather than on `logic` values. `P and Q` yields `Q`'s value, and `P or Q` yields the first succeeding operand's value. `not P` succeeds when `P` fails and always discards `P`'s effects (`not (set X = 5, false?)` leaves `X` unchanged).
- Bindings made inside `and`, `or`, or `not` are not visible afterwards. `if ((X := A[0]) and (Y := A[1]))` cannot use `X` or `Y` in its body. Use comma-separated conditions `if (X := A[0], Y := A[1])` or a multi-line `if:` with one condition per line.

Arithmetic:
- `int / int` is failable and yields `rational`; float division never fails and follows the `Inf` and `NaN` rules in primitives.md. Only `*` mixes `int` and `float` (`2 * 1.5` is `3.0`). `1 + 2.0`, `3.0 - 1`, and `3 / 2.0` are errors (no matching operator overload); convert the `int` operand first with `N * 1.0` (conversions in types.md).
- There is no `%` and there are no bitwise operators: `Mod`, `BitAnd`, `BitOr`, `BitXor`, `BitNot`, `BitShiftLeft`, and `BitShiftRight` are functions (primitives.md).
- `+`, `-`, `*`, `/`, and unary `-` can be defined for a type of your own (functions.md).

## Separators: `;` `,` newline

- Inside parentheses `;` sequences expressions (yielding the value of the last) and `,` builds a tuple: `(1; 2; 3)` is `3`; `(1, 2, 3)` is a tuple. On the same line as the `:=` or the `=` of a binding, the parentheses cannot be dropped: `X := 1; 2` does not bind `2`, and `X := 1, 2` does not bind a tuple.
- Newlines behave like `;`: an expression ends with its line unless the line is left incomplete. An expression continues on the lines that follow after an operator, `:=`, a comma, or an opening bracket.
- In an argument position `;` runs side effects first and passes the last value: `F(Log("x"); 42)` calls `F(42)`. Parameter lists accept only `,`.
- Inside `{}` and `block:` all three separators apply, to expressions and definitions alike. `{A; B; C}` yields `C`; `{A, B, C}` yields a tuple.
- `logic{A?; B?}` and `logic{A?, B?}` are equivalent. `option{1; 2}?` is `2`; `option{1, 2}?` is `(1, 2)`.
- `for (X := 1..3; X <> 2)` and `for (X := 1..3, X <> 2)` are equivalent. One `for` header cannot mix `;` and `,`: `for (X := 1..3, X <> 2; X <> 3)` is rejected.
- `array{1, 2, 3}` and `array{1; 2; 3}` are equivalent. A mix of the two separators in one `array{}` compiles, although the Book calls it an error, and it changes the elements: each comma list becomes one tuple element, so `array{1, 2; 3}` holds the two elements `(1, 2)` and `3`.

## Colon blocks and one-line forms

- A colon opens an indented block on the following lines, and nothing may follow the colon on the same line. `if (C): A` is a parse error; `for (I := 0..3): I`, `loop: A; B`, `block: A; B`, and `point: X := 1` on one line are misread as definitions. This rule holds for every block keyword, for class and struct bodies, and for archetypes written as `point:` with one field per line.
- One-line forms use braces, keywords, or the dot: `if (C) { A } else { B }`, `if (C) then A else B`, `if (C). A else. B`, `for (X : Xs) { Body }`, `loop { A; Sleep(1.0) }`, `block { A; B }`, `point{X := 1}`.
- Colon blocks and one-line forms are equivalent and mix freely, for example a multi-line `if:` condition followed by `then { } else { }`.

## Comments

- Three forms: `# line`, `<# inline or multi-line, nestable #>`, and `<#>` alone on a line. After `<#>` every indented line is part of the comment.

## Gotchas
