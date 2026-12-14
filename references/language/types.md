# Types: subtyping and variance, conversions, `any`, casts, `where` clauses, refinement types, `comparable`, `void` and the `true` type, `false` and the empty tuple, type aliases, `type` and metatypes

## Subtyping and variance

- `any` is the top type, `false` the uninhabited bottom type. `int <: rational`; `car <: vehicle` by inheritance. Interfaces are supertypes of their implementers.
- Arrays, options, and tuples are covariant in their element types (`[]int <: []rational`, `?A <: ?B`). Functions are contravariant in parameters and covariant in results (`type{_(:any):int} <: type{_(:int):any}`).
- Maps are covariant in both key and value: `[dog]int` assigns to `[animal]int` and `[int]dog` to `[int]animal`; the reverse of either is an error. `weak_map` is covariant in key and value the same way. This is a relation between map types only; which keys a lookup or a `set` accepts is a separate rule (containers.md).
- Each set of arguments to a parametric class makes a distinct class, and whether two instantiations are related follows how the class uses each type parameter (classes-interfaces.md). A class is invariant in a type parameter that it uses in both parameter and return positions: instantiations that differ in that argument have no subtype relation even when the arguments do. The only common supertypes of these instantiations are the parent classes and interfaces that they share.
- Numeric types are siblings, not a chain, apart from `int <: rational`.

## Conversions

- Nothing converts implicitly (so a new overload can never silently capture an existing call). `N * 1.0` converts an int to a float. `Floor[F]`, `Ceil[F]`, and `Round[F]` convert a float to an int (primitives.md). `ToString(X)` or interpolation converts a value to text.
- Explicit upcast: `any(42)`, `comparable(15)`, `component(PhysicsComp)`. `void(X)` discards a value.

## `any`

- As the top type, `any` appears as the common supertype of unrelated branches or of unrelated `or` operands, as the element type of a container literal whose parts share nothing else (containers.md), and as the type of an ignored parameter: `First(X:t, :any where t:type):t = X`.
- `any` is a dead end: it supports no equality, is not a map key, and cannot be cast back to anything. Prefer a parametric function with `where t:type`, which preserves the exact type.

## Casts

- Fallible `Type[Value]` between class and interface types: a runtime check that fails if `Value` is not that type; the result is the same instance, not a copy, which `=` confirms for `<unique>` types. A fallible cast to or from primitives, structs, arrays, or options is an error; the one non-object fallible cast is a cast to a refinement type checking its base value, as in `percent[UserInput]` (below). `<castable>` (classes-interfaces.md) is necessary only for `castable_subtype` values, not for these casts.
- In a fallible cast between class and interface types, the argument's own type must be a class or an interface: a value whose type is a type parameter is rejected as the argument, and so is a value whose type is a `castable_subtype` parameter, such as the result of `Entity.GetComponent[ComponentType]`. Binding the value to a local of the base class first makes the cast compile, as in `Plain:component = Found`.
- Infallible `Type(Value)`: compile-time verified upcast (`base(GetDerived())`); a downcast written this way is an error.
- Types as runtime values: a `castable_subtype(component)` holds any `<castable>` subtype of `component` and can perform the cast, be stored, be passed, or be returned (`GetComponentType(Config):castable_subtype(component)`).

## `where` clauses

- The constraint forms are in functions.md. A function-typed parameter is constrained through a type parameter that it shares with another parameter: `ApplyTwice(F:type{_(:t):t}, Value:t where t:type)`.
- Two constraints on one parameter (`t:subtype(comparable), t:subtype(printable)`) are not supported.

## Refinement types

- `percent := type{_X:float where 0.0 <= _X, _X <= 1.0}`. A refinement type has `int` or `float` as its base, and its constraints are comparisons (`<`, `<=`, `>`, `>=`) against literals only. Variables, calls, qualified names, `NaN`, and an int literal for a float base are all errors. `Inf` and `-Inf` are allowed.
- A refinement type is checked at assignment for known values and at runtime through the fallible cast `percent[UserInput]`; passing an out-of-range constant is an error. Refinement types are usable as parameter and return types.
- Overlapping refinement types cannot be used for overloading; disjoint ones can. With overloads on `positive` and `negative`, neither containing zero, a literal is typed by its value at compile time: `F(1.0)` resolves, and `F(0.0)` matches no overload and is an error. A plain `float` argument is an error too and must be cast first, `F(positive[V])`; the cast, not the call, fails for a value in neither range.
- Constraints use exact IEEE representations, so `0.1` is slightly above one tenth. `-0.0` is the same value as `0.0` (primitives.md).

## `comparable`

- The comparable types, and what a comparison yields, are in expressions.md. `=` and `<>` are typed at the common supertype of their operands, which is why a mixed-type comparison such as `0 = 0.0` compiles and then fails.
- Classes have no custom equality, only `<unique>` identity.
- `array{1, 2, 3} = (1, 2, 3)` succeeds: arrays and tuples compare structurally with each other.
- Overloads: `F(:int)` plus `F(:comparable)` is an error; `H(:regular_class)` plus `H(:comparable)` is fine as long as `regular_class` is not `<unique>`.
- A value that is upcast to `comparable` still equals the original value: `comparable("Hello") = "Hello"` succeeds, and so does `array{AsComparable(1)} = array{1}` for a function `AsComparable(X:comparable):comparable = X`.

## `void` and the `true` type

Verse has a single unit value, which carries no information. It is written `false` or `()`, and three types describe it: `void`, `true`, and `tuple()`. The type `true` is a subtype of `logic`, so the unit value is also the `logic` value `false`. The `logic` value `true` is a different value and is not of type `true`.

- `void` is a type name, not a literal: the return type of effect-only functions. Technically it is a function that accepts any value and evaluates to the value `false`, which `void(X)` does explicitly. A `void` function body may therefore end in any expression, which is still evaluated, and callers get the unit value instead of that expression's value. `Discard(X:void)` takes any argument, and a field can be `Setting:void = array{1, 2}`. A `:void` parameter also accepts the empty call `F()` and the type name `F(void)`.
- A `void` result is the unit value, so it can be used as a `logic`: it assigns to a `logic`, and `?` can query it. Its `logic` value is `false`, so the query fails.
- Variance: `F:int -> void = IntIdentity` and `G:int -> int = AcceptVoid` are fine; `H:void -> int = IntIdentity` is an error. Conversion to `void` extends through containers where the parameter is declared with `void`: `[]int` passes to a `[]void` parameter. When `[]void` reaches a parameter through a type parameter, as in `box([]void){}.Put(Y)` for a class `box(t:type)` with the method `Put(:t)`, the conversion does not apply: the parameter then takes only a `[]void` or a `[]true` value.
- `true` as a type is `void` under another name: a `void`-typed value assigns to `true`, a `true`-typed value assigns to `void`, `?void` assigns to `?true`, and a `loop` yields a `true`-typed value. The one difference is that the `void` annotation converts any initializer, while the `true` annotation accepts only the unit value: `X:true = false` and `X:true = ()` compile, and `X:true = true` and `X:true = void` are errors. No code needs the type name in practice.

## `false` and the empty tuple

- `false` as a value is the unit value: a `logic` value, the empty option, and the empty tuple. It also stands in for an empty array: `Empty:[]int = false` compiles. It does not stand in for an empty map: `M:[int]int = false` is an error.
- `false` as a type is the uninhabited bottom type, a subtype of every type. `return`, `break`, and `Err` have the type `false`, which is why they fit any type context and why a `<computes>:false` function fits a slot returning `int`. No value has this type, the value `false` included: `X:false = false` is an error.
- The empty tuple `()` is the only value of the unit type `tuple()`, and it is the same value as `false`: `() = false` succeeds, and both `Unit:tuple() = false` and `X:true = ()` compile. The empty tuple matters where a type argument is required: `event()` is `event(tuple())`. `E.Signal()` therefore passes `()`, and `E.Await()` returns `()`. Likewise, a call with no arguments passes `()` to any `tuple()` parameter.

## Type aliases

- `coordinate := tuple(float, float, float)`, `validator := int -> logic`, `update_handler := type{_(:float):void}`, `player_id := int`. An alias can be defined only at module scope, and a use before its definition is an error (modules.md). An alias is not a first-class value. An alias is not a new type: `player_id` and `game_id` both alias `int` and interchange freely.
- Aliases may be parametric: `string_map(t:type) := [string]t`, `predicate(t:type) := t -> logic`, `pair(t:type, u:type) := tuple(t, u)`.
- A recursive alias such as `tree(t:type) := []tree(t)` is an error; wrap the recursion in a class.
- Access specifiers apply to type aliases; an alias cannot be more visible than the type it names.

## `type` and metatypes

- `type` is the metatype: every type is a value of it, `IntType:type = int`. Because types are first-class, a function may return a type such as `int` or `string`, and a map may hold types: `TypeRegistry:[string]type = map{"Integer" => int}`. Type parameters come from `where` clauses (functions.md). An explicit one is an ordinary `type` parameter: `MaybeValue(T:type, Value:t, Cond:logic where t:subtype(T)):?T`, called `MaybeValue(int, 5, false)`.
- There is no way to construct an arbitrary `t`: `MakeValue(T:type):T` is impossible. There is no runtime introspection of type structure, and every type parameter must be inferable or passed. A `where` clause cannot open a parameter list, so `MakeDefault(where t:type):t` is rejected as a parse error. A module-scope constant typed `:type` cannot hold a type expression such as `[]int`, `?int`, `int -> string`, `subtype(x)`, or `type{...}`. Type aliases (above) use `:=`.
- `subtype(T)` holds a runtime type value that is a subtype of `T`, for any `T` (primitives, enums, classes, interfaces). `var AnimalType:subtype(animal) = dog`. `subtype(T) <: subtype(U)` when `T <: U`, and `subtype(T) <: type`. `subtype(T)` is not itself a value and takes exactly one argument. In the annotation of a definition, a collection or function type inside `subtype(...)` must be named by an alias: `ArrayType:subtype([]int) = []int` is rejected, and `ArrayType:subtype(int_array) = int_array` compiles after `int_array := []int`. A parameter type takes the inline form: `F(T:subtype([]int))` compiles.
- `concrete_subtype(T)`, for a class or interface `T`, holds a `<concrete>` class (every field has a default) that is a subtype of `T`. A `concrete_subtype(T)` value `EntityType` instantiates its class with the empty archetype `EntityType{}` and accepts no field initializers. `EntityType{}` works when the type value is held in a class field. On a function parameter `Kind`, `Kind{}` is rejected, and so is `Held{}` after `Held := Kind`. After `Held:concrete_subtype(T) = Kind`, with the type annotation, `Held{}` compiles, although the Book says that the archetype syntax is restricted to class fields.
- `castable_subtype(T)` holds a `<castable>` subtype of `T` usable for casts (Casts, above); `castable_concrete_subtype(T)` combines `castable_subtype(T)` and `concrete_subtype(T)`. Scene Graph APIs take `castable_subtype` parameters: `Entity.GetComponent(component_type:castable_subtype(component))<decides>`, `FindDescendantEntities(entity_type:castable_subtype(entity))`.
- `classifiable_subset(t)` and `MakeClassifiableSubset` compile but are experimental (their use draws a warning and blocks publishing), and `classifiable_subset_var` and `MakeClassifiableSubsetVar` are Epic-internal and do not compile.

## Gotchas
