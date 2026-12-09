# Structs and enums: declaration, parametric structs, open and closed enums, enum value qualification

## Structs

- Declare a struct as `vector2 := struct:` with one field per line, such as `X:float = 0.0`. Fields are public, and `<private>` on a struct field is an error. A struct has no methods, constructors, or inheritance. Behavior attaches through extension methods (functions.md).
- Construct a struct with the archetype syntax and the fields' defaults: `vector2{}`, `vector2{X := 100.0}`. Assignment copies (value semantics, mutability.md).
- `=` and `<>` compare field by field when every field is comparable (expressions.md).
- `struct<persistable>` may be stored persistently, cannot be parametric, and is frozen once published (persistable.md).
- Parametric structs: the struct `wrapper(t:type) := struct:` with the field `Value:t` is built as `wrapper(int){Value := 42}`, accepted by a parametric function `Unwrap(W:wrapper(t) where t:type):t = W.Value`, and nestable as `wrapper(wrapper(int))`.
- A struct cannot declare `var` fields. Field mutation needs a `struct<computes>` held in a `var`; otherwise rebuild the struct with `S2 := s{X := 1}` (mutability.md).

## Enums

- Declare an enum as `game_state := enum:` with one value per line, or inline as `enum{A, B, C}`.
- The enum name is a type; values are written `game_state.Playing`.
- An enum must be the direct right-hand side of a module-level or class-level definition. An `enum{}` literal cannot appear inside an expression, and an enum cannot be defined inside a function.
- `<closed>` is the default: the value set is fixed forever and `case` can be exhaustive. `<open>` allows adding values after publication, so `case` over an open enum always needs `_` or a `<decides>` context (exhaustiveness rules in control-flow.md).
- Qualify an enum value as `(enum_name:)Value` in the enum's definition to avoid a collision with an outer name or to use a reserved word: `(keyword_enum:)for`. The colliding outer name may be the enum's own name.
- Values are comparable with `=` and `<>` and usable as map keys. Values of two different enum types can be compared and are always unequal.
- Persistence needs `enum<persistable>` (persistable.md).

## Gotchas
