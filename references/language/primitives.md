# Primitives: intrinsics, `int`, `rational`, `float`, math functions, `logic`, `char`, `char32`, `string`, `ToString` and `ToDiagnostic`

## Intrinsics

Intrinsics are operations that the compiler synthesizes: the operators, container indexing, and functions such as `Abs`. No digest lists them. The Book of Verse's Runtime API page (`https://verselang.github.io/book/api/verse_runtime_api.html`) gives each one's signature and effects, as Epic's main development branch has them. Intrinsics are not first-class values: `F := Abs` and `Apply(Abs, -42)` are errors. To pass an intrinsic around, wrap it in a named function.

## `int`

- An `int` has arbitrary precision at runtime. An `int` literal must fit in a signed 64-bit integer. `int` values beyond the signed 64-bit range cannot be interpolated into strings or persisted.
- `+ - *` always succeed. `/` on ints is failable (division by `0` fails) and yields `rational`, so there is no `set N /= 2` for ints.
- Bitwise functions on two's-complement ints: `BitAnd`, `BitOr`, `BitXor`, `BitNot` (`BitNot(X) = -X - 1`). A bit is tested with `BitAnd(Flags, 4) = 4`, set with `BitOr(Flags, 4)`, cleared with `BitAnd(Flags, BitNot(4))`, and toggled with `BitXor(Flags, 4)`. Parity is tested with `BitAnd(X, 1) = 0`.

## `rational`

- No literal: `7 / 3` creates a rational, and Epic's APIs use the type too (`Position:rational` parameters). A rational is exact and is reduced to lowest terms for `=`, with the sign normalized to the numerator. Whole-valued rationals equal ints: `(4 / 2) = 2` succeeds.
- `int` is a subtype of `rational`: pass an int where a rational is expected. Returning a rational as `int` is an error, and so is overloading one function name on `int` and `rational`.
- `Floor(R)` and `Ceil(R)` on a rational never fail and return `int`. `Floor` rounds toward negative infinity, not toward zero: `Floor((-5) / 2) = -3`, `Ceil((-5) / 2) = -2`.
- Typical use: `if (Quivers := Floor(Coins / CoinsPerQuiver))`, where the division is the failable part.

## `float`

- IEEE 754 double with deviations: exactly one `NaN`, `NaN = NaN` succeeds, every value equals itself, no negative zero.
- Literals need a decimal point (expressions.md). Overflow and `1.0 / 0.0` give `Inf`, or `-Inf` when negative. `0.0 / 0.0`, `Sqrt(-1.0)`, and `Inf - Inf` are `NaN`. `NaN` propagates through arithmetic.
- Constants: `PiFloat`, `Inf`, `-Inf`, `NaN`.

## Math functions

| Function | Signature | Notes |
|---|---|---|
| `Abs` | `(int):int`, `(float):float` | |
| `Min`, `Max` | `(int, int):int`, `(float, float):float` | `NaN` in, `NaN` out. |
| `Floor`, `Ceil`, `Round`, `Int` | `(float)<reads><decides>:int` | Fail on non-finite input. `Round` is round-half-to-even: `Round[2.5] = 2`, `Round[-1.5] = -2`. `Int` truncates toward zero. |
| `Sqrt`, `Exp`, `Ln` | `(float)<reads>:float` | `Ln(0.0) = -Inf`, `Ln(-1.0) = NaN`. |
| `Pow` | `(Base:float, Exponent:float)<reads>:float` | `Pow(0.0, 0.0) = 1.0`, `Pow(NaN, 0.0) = 1.0`, `Pow(1.0, NaN) = 1.0`. |
| `Log` | `(Base:float, Value:float)<reads>:float` | |
| `Sin`, `Cos`, `Tan`, `ArcSin`, `ArcCos`, `ArcTan` | `(float)<reads>:float`, plus `ArcTan(Y, X)` | Radians. `Sin(Inf) = NaN`. `ArcSin` and `ArcCos` clamp an argument outside `[-1, 1]`, so `ArcSin(2.0) = PiFloat / 2.0`. |
| `Sinh`, `Cosh`, `Tanh`, `ArSinh`, `ArCosh`, `ArTanh` | `(float)<reads>:float` | `ArCosh(-1.0) = NaN`. |
| `Mod`, `Quotient` | `(int, int)<decides>:int` | Fail on a zero divisor. Euclidean: `0 <= Mod[D, M] < Abs(M)` always holds, so `Mod[-15, 4] = 1` and `Quotient[-15, 4] = -4`. `D = Quotient[D, M] * M + Mod[D, M]` always holds. |
| `Sgn` | `(int):int`, `(float):float` | `Sgn(NaN) = NaN`. |
| `Lerp` | `(From:float, To:float, Parameter:float)<reads>:float` | `From * (1.0 - Parameter) + To * Parameter`; extrapolates outside 0..1. |
| `IsFinite` | method `X.IsFinite[]<decides>:float` | Fails for `Inf`, `-Inf`, `NaN`. Yields `X` on success. |

## `logic`

- The values of `logic` are `true` and `false`. Only `?`, `=`, and `<>` apply to a `logic` value. `Flag?` succeeds when `Flag` is `true`. Prefer success and failure (`<decides>`) over returning `logic` for "did it work" results.
- `logic{Expr}` converts a failable expression to the value `true` or the value `false` (failure.md).

## `char`, `char32`, `string`

- `char` is one UTF-8 code unit (a byte); `char32` is a Unicode code point. Every non-ASCII character literal is a `char32` and every ASCII character literal a `char`, so `C:char = 'é'` and `D:char32 = 'e'` are both errors (literal forms in expressions.md). There is no implicit conversion between `char`, `char32`, and `int` (types.md).
- `string` is `[]char`: `S[I]` is failable, `S.Length` counts bytes (`"José".Length = 5`), `var` strings allow `set S[0] = 'F'`, and `+` concatenates. `=` and `<>` compare code units exactly, case-sensitive and without Unicode normalization, so precomposed and combining forms differ.

## `ToString` and `ToDiagnostic`

- `ToString` is built in for `int`, `float`, `char`, and `string`. Interpolation `"{X}"` needs a `ToString` overload in scope. `"{Flag}"` does not compile, because there is no `ToString` overload for `logic`, `char32`, enums, and user types. Write `if (Flag?) then "true" else "false"`, or define your own overload, `ToString(X:my_type):string`, which interpolation then picks up. The `float` overload is `<reads>`; the `int`, `char`, and `string` overloads are `<computes>`. The `float` overload formats a finite value with six digits after the decimal point: `98.5` becomes `98.500000`.
- A `<localizes>` message renders an `int` parameter with thousands separators (access.md).
- `ToDiagnostic(X:any)` gives a `diagnostic` debug representation, which `Print` accepts; the representation's format is unstable across versions. `ToDiagnostic` is `<reads>`, so a `<computes>` function cannot call it.

## Gotchas
