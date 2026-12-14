# Mutability: `var` and `set` rules, value versus reference semantics, updating collections, shadowing

## Declaring and assigning

- Immutable by default: `Score:int = 100`. A `var` is mutable: `var Health:float = 100.0`, then `set Health = 75.0`.
- `var` requires an explicit type (`var X := 0` is an error) and, in local scope, an initial value. Class and interface fields may omit the value and take it at construction.
- Declaring, reading, and setting a `var` are heap effects (effects.md).
- `set` evaluates its target, index expressions included, before the right-hand side, so an index variable changed inside a `block` on the right does not move the target.
- `set X = V` rejects a failable `V`, even inside a failure context: `if (set X = Xs[0])` is an error, reported as not yet implemented. `set X += V` accepts a failable `V`: `if (set X += Xs[0])` compiles.
- No shadowing anywhere: a declared name cannot be redeclared with `:=` or `var` in the same scope or any nested block (the compiler's error calls the name ambiguous), so `A := B` when `A` exists is an error rather than an assignment. `(local:)` separates a local from a same-named module or class member (modules.md).

## Value semantics: structs, arrays, maps, tuples

The element and entry writes in this file's examples are failable expressions; real code puts these writes in a failure context (failure.md).

- A `var` holding a `struct<computes>` is deeply mutable: `set Stats.Position.X = 100.0` works through nested fields. A plain `struct` allows no field writes at all (`set S.X = 1` is an error) and must be reconstructed to change a value. Assignment, passing, and storing copy the whole value.
- Arrays and maps are copied whole on assignment, passing, and storing. The copies are independent: `var Copy:[]int = Original` then `set Copy[0] = 999` leaves `Original` untouched. Extracting an element (`Y := X[0]`) copies it.
- Struct elements inside an array are independent copies: `set A[0].I = 99` on a `struct<computes>` changes one element.
- Tuples can only be replaced as a whole: `set T = (30, 40)` is fine and `set T(0) = 70` is an error.

## Reference semantics: classes

- Assigning a class instance shares it by reference; `var` on a variable of class type only lets the variable be reassigned to a different class instance.
- `set Player1.Health = 50.0` works through a non-`var` `Player1` variable when `Health` is a `var` field. `set C.X = 30` on a non-`var` field is an error, even if `C` is a `var` variable.
- Class instances inside arrays or maps are shared: `array{C, C, C}` holds one class instance three times, and `set A[0].I = 30` shows through every slot.
- A `set` path is a chain of reads ending at the location written. The reads may pass through anything that holds a class reference, immutable or not: a non-`var` field, an array element, a map entry, or a struct member. `set O.Inner.X = 5` compiles with `Inner` immutable and `X` a `var` field. What must be writable is the part that changes: the final location and every struct, array, or map between it and the nearest `var` or class reference. `set S.C.Field.Value = 10` is therefore an error when `Field` is a non-`var` class field holding a struct.

## Updating collections

- `set A[I] = V` requires `A` to be `var`. The bounds rules for element writes and the insertion rules for entry writes are in containers.md.
- On a nested `set` path, every intermediate access must succeed or the whole `set` fails: `set Grid["oranges"][0] = 10` fails when the key is absent, although `set Grid["oranges"] = array{}` would insert it.
- Compound forms (expressions.md) work on any `set` path: `set N.Inner.X += array{10}`, `set M[42] += array{1}`, `set Nums[0][0] *= 42`.

## Gotchas
