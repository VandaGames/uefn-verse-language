# Containers: option, tuple, array and its methods, map, `weak_map`

## Option `?t`

- `option{42}` holds a value, and the block form `option:` wraps the last value of its indented body. The empty option is spelled `false`: `var B:?int = false`.
- `A?` unwraps and is failable. `option{Failable[]}` wraps a failable expression into an option: success gives a value, failure gives `false`.
- Options are immutable values, but a `var` can be reassigned: `set C = option{2}`.
- Search idiom: return `option{I}` on a hit and `false` on a miss, then unwrap at the call site.

## Tuple

- Groups two or more values of mixed types, `(1, 2.0, "three")`, typed `tuple(int, float, string)`; tuples nest. The element access `T(0)` on a tuple `T` is compile-time checked, so it cannot fail. The empty tuple `()` is the unit value (types.md).
- Flattening: passing one tuple to a function with matching parameters flattens it, so `F(MyTuple)` calls `F(1, "two")` (functions.md).
- `sync` yields a tuple of its arms' results.
- Elements cannot be mutated in place; replace the whole tuple (mutability.md). Outside a parameter list, elements come out by index only: `(A, B) := T` is an error (functions.md).

## Array `[]t` and its methods

- An array is written `array{}`, `array{1, 2, 3}`, or in the indented `array:` form. Arrays are immutable values with copy semantics; a `var` can be reassigned or element-updated (`set D[0] = 3` builds a new array behind the scenes).
- For an array `A`, `A[I]` is failable, and `A.Length` is the element count. `A + B` concatenates two arrays, and `set A += array{4}` appends. `+` and `+=` also accept a tuple: `set Nums += (7, 8, 9)`.
- `set A[I] = V` is a failable expression; it fails when `I` is negative or `I >= A.Length`.
- Iterate with `for (X : A)`, `for (I -> X : A)`, or `for (I := 0..A.Length - 1, X := A[I])`.
- Nested arrays come from nested `for` and may be jagged. They work as class field defaults: `Tiles:[][]tile = for (Y := 0..9) { for (X := 0..9) { tile{Position := (X, Y)} } }`.
- An empty literal needs a type annotation. `Empty := array{}` compiles without an annotation, although the Book says that the compiler cannot determine the type of such a literal. The type of an array literal is an array of the common supertype of its elements: `[]class1` for two subclasses of `class1`, `[]comparable` for `array{42, 13.37, true}`, `[]any` when nothing is shared.

Tuple to array, one way only:
- A tuple whose elements fit the element type assigns to an array: `Y:[]int = (1, 2)`.
- A function whose single parameter is an array accepts multiple arguments or one tuple: `Sum(1, 2, 3)`, `Sum((5, 6))`, and `Sum(Values)` for a tuple variable `Values`. Each argument or tuple element may be of a subtype of the parameter's element type, and a `[]any` parameter takes any tuple. The conversion applies inside nested types: `((1, 2), (3, 4))` becomes `[][]int`, `option{(1, 2)}` becomes `?[]int`, and `((1, 2), 3)` becomes `tuple([]int, int)`.
- Arrays never convert to tuples.

Slicing and methods: all the calls in the table below are extension methods on `[]t` except `Concatenate`. Each returns a new array, except `Find`, which returns an index, and `Last`, which returns an element. All are `<computes>` except `ReplaceAll`, which is `<transacts>`. The calls that match elements need `t:subtype(comparable)`: `Find`, `RemoveFirstElement`, `RemoveAllElements`, `ReplaceFirstElement`, `ReplaceAllElements`, and `ReplaceAll`. Sorting is `SortBy`, from `/UnrealEngine.com/Temporary`, and shuffling is `Shuffle`, from `/Verse.org/Random`.

| Call | Operation | Fails when |
|---|---|---|
| `A.Slice[Start, End]` | Elements from `Start` up to, excluding, `End` | Negative index, out of range, `Start > End` |
| `A.Slice[Start]` | From `Start` to the end | Negative index or out of range |
| `A.Last[]` | The last element | Empty array |
| `A.Last[Offset]` | The element `Offset` places before the last | Negative `Offset` or `Offset >= Length` |
| `A.Find[X]` | Index of the first `X` | Not found |
| `A.RemoveFirstElement[X]` | Drop the first `X` | Not found |
| `A.RemoveAllElements(X)` | Drop every `X` | Never |
| `A.Remove[From, To]` | Drop indices `From` up to, excluding, `To` | Negative index, out of range, `From > To` |
| `A.RemoveElement[Index]` | Drop the element at `Index` | Negative index or out of range |
| `A.ReplaceFirstElement[Old, New]` | Replace the first `Old` | Not found |
| `A.ReplaceAllElements(Old, New)` | Replace every `Old` | Never |
| `A.ReplaceElement[Index, New]` | Replace at `Index` | Negative index or out of range |
| `A.ReplaceAll(Pattern, Replacement)` | Replace every contiguous `Pattern`. The replacement may be any length, including empty. Case sensitive. | Never |
| `A.Insert[Index, Elements]` | Insert an array at `Index`; `Index = A.Length` appends | Negative index or beyond `Length` |
| `Concatenate(Arrays:[][]t)` | Flatten. Takes any number of arrays via the tuple-to-array conversion. `Concatenate()` yields `array{}`. | Never |

`Slice` and `ReplaceAll` also work on strings: `"hello".Slice[1, 4] = "ell"`.

## Map `[k]v`

- `map{"ant" => 0.0001, ...}`; `map{}` needs a type from context. `Empty := map{}` compiles without an annotation, although the Book says that an empty map takes its key and value types from context, as an empty array does. Lookup `M[K]` is failable, amortized O(1), and never inserts. `M.Length` is the entry count.
- `set M[K] = V` inserts or updates and is failable; `set M[K] += 1` fails if `K` is absent.
- Idiom for a set: a map to `logic` that stores only `true`, `var Seen:[string]logic = map{}`. Insert with `set Seen[Name] = true` and test membership with `Seen[Name]`.
- No delete operation: to remove the key `Gone` from a map `M`, build a new map in a `var New` with `for (K -> V : M, K <> Gone) { if (set New[K] = V) {} }`. The `for` body is not a failure context, so the entry write needs the `if`.
- Insertion order is preserved: `for (K -> V : M)` iterates in it. Equality requires the same entry order, so `map{"a" => 1, "b" => 2} <> map{"b" => 2, "a" => 1}`. New keys append, and updates do not re-order. Duplicate keys in a literal take the position and the value of their last occurrence.
- Keys must be `comparable` (expressions.md). `float` keys include `Inf` and `NaN`, and `rational` keys reduce (`1/2` and `2/4` are one key). As keys, maps and arrays other than `string` are not yet implemented and are errors; tuple, option, struct, enum, and `logic` keys work. An option or a tuple that holds such an array is rejected as a key too: `?[]int` and `tuple(int, []int)` are errors.
- A key in a map literal cannot be a failable expression, since failure in map literal keys is not implemented: `map{1/2 => "half"}` is rejected. Bind the key in a failure context first, as `Half := 1/2`, and write `map{Half => "half"}`.
- The key type of a map literal is inferred as the common supertype of its keys, and the value type as the common supertype of its values.
- Lookup keys: `M[K]` accepts any comparable `K`. For a class `dog` that inherits from `animal`, `DogMap[AnimalKey]` compiles and finds the entry whose key is the dog that `AnimalKey:animal` holds, and `AnimalMap[DogKey]` compiles too. A lookup with a key of an unrelated type, such as `DogMap[7]`, compiles with a warning that the lookup is unlikely to succeed, and so does a lookup on `DogMap` with a key of a sibling class of `dog`. Accepting any comparable `K` is a lookup convenience, not contravariance.
- Write keys: `set M[K] = V` needs a `K` of the declared key type. `set AnimalMap[DogKey] = 1` therefore compiles, and `set DogMap[AnimalKey] = 1` is an error.
- Assignability between map types is covariance in key and value (types.md).
- Nested: `[string][int]string`; lookups chain in one failure context, `if (V := M["numbers"][1])`, and writes chain the same way (mutability.md).
- `ConcatenateMaps(M1, M2)` merges exactly two maps. For a key that both maps hold, the value from `M2` wins. For more maps, chain calls of `ConcatenateMaps`.

## Weak map `weak_map(k, v)`

- Supertype of `map`, built for persistence: a `[dog]v` map assigns to a `weak_map(animal, v)` (variance in types.md). Declare `var W:weak_map(int, int) = map{}`; entry reads and writes work like a map.
- Not available: `.Length`, iteration, `ConcatenateMaps`, and being `comparable`. Since a weak map is not `comparable`, it has no `=`. Keep the keys in a separate array when iteration is needed.
- Module-scoped `var` weak maps have further restrictions. The whole map cannot be read or replaced, but an entry can. The key type must carry `<module_scoped_var_weak_map_key>`, which `player` and `session` carry. The value type of a `player`-keyed map must be persistable (persistable.md). Partial updates through an entry (`set Data[K].Level = 5`) follow the ordinary mutation rules (mutability.md), and every update rolls back with a failed transaction like any other `set` (failure.md).

## Gotchas
