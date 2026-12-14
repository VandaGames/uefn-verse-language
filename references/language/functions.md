# Functions: declaration and parameters, tuples as arguments, extension methods, function values and types, parametric functions, overloading and distinctness, operator overloading

## Declaration and parameters

- `Name(Param:type, ...)<effects>:return_type = body`. The effect specifiers are in effects.md. The body's last expression is the result; `return` exits early (control-flow.md). The return type is mandatory: `F(X:int) := X + 1`, which leaves the type to be inferred from the body, is an unreleased form that the compiler rejects. Recursion is automatically available, and so are forward references from a function body (modules.md).
- Named parameters are declared with a leading `?` and passed as `?Name := Value`: `Log(Message:string, ?Level:int = 1, ?Color:string = "white")`, called `Log("Warn", ?Level := 2)`. Before the type, as in `Level:?int`, the `?` marks an option and the parameter is positional. A named parameter without a default is still required, just passed by name.
- Once a parameter is named, every parameter after it must be named. Positional arguments come first in a call; a named argument before a positional one is an error.
- Defaults are evaluated in the defining scope and may use module-level definitions, class members, and earlier parameters (`?End:int = Start + 10`). Virtual dispatch applies to the class members that a default uses.
- Argument evaluation order: positional left to right, then named arguments in the order written, then defaults in parameter order.

## Tuples as arguments

- A tuple flattens into positional parameters: `Add(Args)` with `Args := (3, 5)`. Arguments unflatten into a single tuple parameter: `F(3, 5)` for `F(P:tuple(int, int))`.
- A tuple variable cannot be mixed with named arguments: `Calculate(Args, ?C := 5)` is an error; `Calculate(1, 2, ?C := 5)` is fine.
- Parameters can destructure tuples inline, to any depth: `Func(A:int, (B:int, C:int), D:int)`, called as `Func(1, (2, 3), 4)`, `Func(1, X, 4)`, or `Func(Y)` with the whole argument list as one tuple. A destructured tuple may contain named parameters: `SumValues(A:int, (X:int, (Y:int, ?Z:int = 0)))`. Destructuring exists only in parameter lists: `(A, B) := Pair`, `for ((X, Y) : Pairs)`, and `for (K -> (X, Y) : M)` are all errors; read a tuple's elements with `Pair(0)`.
- A tuple parameter holding only named parameters still needs an explicit `()` at the call site when all defaults are used: `Configure(5, ())`. The need for the explicit `()` is a known limitation.
- Because of flattening, `F(P:tuple(int, int))` cannot coexist with `F(X:int, Y:int)` or `F(Xs:[]int)`.

## Extension methods

- The syntax puts the receiver in parentheses before the name: `(Value:int).Double():int = Value * 2`, called `5.Double()` or `X.Double()`. A parametric receiver carries its `where` clause inside the parentheses, as Epic's own array methods do: `(Input:[]t where t:subtype(comparable)).Find<public>(ElementToFind:t)<computes><decides>:int`.
- Any receiver type works: primitives, `tuple(int, int)`, arrays `(Vals:[]int).Sum()`, maps `(M:[int]string).Keys()`, structs, interfaces, and classes `(C:my_class).AddScore(Points:int):void = set C.Score += Points`. A tuple receiver must be written as a tuple type, not destructured.
- Named parameters, overloading by receiver type, and flattening a tuple into positional parameters (`Origin.Translate(Delta)`) all work. The exception is a call that passes one of two named arguments (Gotchas).
- An extension method must be called (`F := 5.Double` is an error), and it cannot share a signature with a method that the receiver's class or interface already defines. An extension method is scoped like a function. An extension method defined inside a class body may use that class's members.

## Function values and types

- Functions are first-class. There are no lambdas and no local function definitions yet, so a function value is always a named module-level function or a method.
- Type syntax: `type{_(:int, :string)<decides><transacts>:float}`, or the arrow form `int -> logic`. `_` stands for the function's name, and parameter names may be omitted. Effects are part of the type. In a parameter list, a function type has a shorthand: `Map(Items:[]t, F(:t):u where t:type, u:type)`.
- Uses: fields (`Operation:type{_(:int, :int):int}`), locals whose value is chosen by a condition, arrays `[]type{_():int}`, and handlers of option type. A handler of option type, such as `var Handler:?type{_():int} = false`, is invoked as `Handler?() or Default()`.
- Variance: parameters are contravariant, returns covariant, and effects covariant. A function type with fewer effects is therefore a subtype of the same type with more effects (effects.md). A function type with defaulted named parameters is a subtype of the same type without them. Named parameter names are part of the type and must match; default values are not part of the type.

## Parametric functions

- Type parameters live in a `where` clause: `Identity(X:t where t:type):t = X`; `Pair(X:t, Y:u where t:type, u:type):tuple(t, u)`; `First(Items:[]t where t:type)<decides><transacts>:t = Items[0]`.
- Inference keeps full container structure (`[int][]string` stays `[int][]string`, unlike `any`). Passing several values to a single `t` parameter infers a tuple, or an array when the call site expects one: `R:[]int = Identity(1, 2)`.
- Constraints: `t:type`, `t:subtype(vehicle)`, `t:subtype(comparable)`, and `u:subtype(t)`. `t:subtype(comparable)` enables `=` and `<>`.
- Polarity: a type parameter may appear contravariantly as a parameter type, and covariantly as a return type or as the element, map key, or map value type of a result. Returning a type that is invariant in `t`, such as a class with a `var X:t` field, is an error.

## Overloading and distinctness

- Overloads differ by parameter types; the argument types pick the overload. An overloaded name cannot be captured as a value.
- Effects alone never distinguish overloads, but different parameter types with different effects are fine (`Process(X:float):float` with `Process(X:int)<decides><transacts>:int`).
- Named parameters: order and defaults do not create distinctness; two all-default signatures are indistinct, since a call with no arguments fits both. Different names, a named parameter versus a positional one, or different positional types do distinguish two signatures. A different required-parameter set does not by itself make two signatures distinct: the pair is indistinct as soon as one call fits both. `F(?A:int, ?B:int = 0)` beside `F(?A:int = 0, ?B:int)` is an error because `F(?A := 1, ?B := 2)` fits both; `F(?Y:int, ?X:int = 42)` beside `F(?X:int)` is fine because no call fits both.
- Subclasses may add overloads. A subclass method sharing a parent method's name must either have a parameter type distinct from every parent overload or override exactly one parent overload with `<override>`; an overlapping parameter type (such as a subtype of a parent overload's parameter type) without `<override>` is an error.
- Interfaces may declare overloaded methods.
- A constant or variable cannot share a name with a function; only functions overload. A call whose argument has the bottom type (a bare `return`, `break`, or `Err(...)`) matches every overload and is an error.

The compiler treats these type pairs as not distinct, so they cannot be overloaded on:

| Pair | Why |
|---|---|
| `?t` and `logic` | both contain `false` |
| `?a` and `?b`, whatever `a` and `b` | both contain `false` |
| `[]t` and `[k]t`, whatever `k` is | |
| a function type and an array | an overloaded function could match both |
| a function type and a map | |
| two function types differing only in effects | fewer effects is a subtype (effects.md) |
| two function types with different parameter or return types | an overloaded function could match both |
| an interface and any class, even one that does not implement it | a subclass might implement it |
| a class and its subclass | a subclass value fits both |
| `void` and anything | `void` accepts any value |
| `tuple()` and `[]t`; `tuple(b, c)` and `[]a` unless every element type is distinct from `a` | a tuple converts to an array (containers.md) |
| `tuple(a)` and `[int]a`, although `tuple(a)` and `[logic]a` are distinct | |
| `tuple(int)` and `?int`, although `tuple(a)` and `?a` are distinct for any other `a` | |

## Operator overloading

- An operator is a function whose name starts with `operator` or `prefix` and ends in a quoted part (expressions.md): `A + B` calls `operator'+'(A, B)`, and `-A` calls `prefix'-'(A)`. A function with such a name, declared at module level, defines the operator for a type of your own: `operator'+'(A:vec2, B:vec2):vec2 = vec2{X := A.X + B.X, Y := A.Y + B.Y}`.
- Only these operator functions can be defined: `operator'+'`, `operator'-'`, `operator'*'`, `operator'/'`, and `prefix'-'`. Every other operator name is reserved, so comparisons, compound assignments, and indexing cannot be defined for a type.
- Defining `operator'+'` for a type does not give the type `+=`: `set X += Y` is an error.
- A method or an extension method named `operator'+'` compiles, but `A + B` never calls it.

## Gotchas

- With `F(X:?int, ?Flag:logic = false)`, the call `F(false)` is rejected. `F(false, ?Flag := true)` compiles, and `F(Unset)` compiles after `Unset:?int = false`.
- An extension method rejects the literal `false` as the argument for an option parameter. With `(N:int).Add(X:?int)`, `N.Add(false)` is an error, while a function `Add(N:int, X:?int)` and a class method accept `false` for `X`. Bind the empty option to a typed constant first: `None:?int = false`, then `N.Add(None)`.
- An argument written `Name := Value`, with no `?`, is not a named argument: it defines a local `Name` in the calling function and passes the value by position. `Add(1, Bonus := 2)` therefore compiles against `Add(First:int, Second:int)`.
- A call that passes one of two named arguments is rejected by an extension method whose two parameters are both named, and by a tuple parameter that holds two named parameters and nothing else. With a single named parameter in either place, the call compiles. With `(N:int).Sum(?X:int = 1, ?Y:int = 1)`, `N.Sum()` and `N.Sum(?X := 5, ?Y := 5)` compile and `N.Sum(?X := 9)` is an error. With `Configure(A:int, (?B:int = 0, ?C:int = 0))`, `Configure(5, (?B := 2, ?C := 3))` compiles and `Configure(5, (?B := 2))` is an error.
