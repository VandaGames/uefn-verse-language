# Modules: folders as modules and definition order, inline modules and module bodies, paths, `using` and `import`, qualification and `(local:)`, `using` on a local, module-scope variables and constants

## Folders as modules and definition order

- Every folder in a Verse project is a module named after the folder; all `.verse` files in it share one namespace and see each other without imports. Subfolders are nested modules and see every enclosing module's definitions without an import. The enclosing module reaches a nested module's definitions only qualified as `Sub.Name` or through `using { Sub }`.
- Definition order does not matter for function bodies, class bodies, and field defaults: they may reference a class, function, or constant declared later or in another file of the module. Whatever the order, a field default may call only converging functions (classes-interfaces.md). Functions may recurse.
- Definition order matters in three cases. A type alias must be defined before use (types.md). A parametric class, struct, or interface must be defined before the field types and function signatures that use an instantiation of it. For a type alias and for a parametric type, definition order matters across files as well: a folder's files are ordered by name, a folder's own files come before the files of its subfolders, and sibling folders are ordered by name. When a field type or a function signature comes before the parametric type that it uses, the compiler reports the error at the type's definition and not at the use: "Can't access a function from a preceding type". A module-scope initializer may reference another module-scope constant only when that constant is defined earlier in the same file; a reference to one defined later or in another file is an error, "isn't implemented yet".
- Where a type parameter has a bound, `t:subtype(base)`, an instantiation of the parametric type also needs the class that is passed for `t` to be defined first: above the instantiation in the same file, or in a file that comes earlier. The rule applies to an instantiation in a field's type, in a function signature, in a class's parent list, and in the type of a module-scope constant. The compiler reports the error at the type argument, and its message does not mention the order: "This function parameter expects a value of type subtype(base), but this argument is an incompatible value of type type(my_class, my_class)". An instantiation in a function body compiles whatever the order, and so does an instantiation whose type parameter has no bound, such as `event(my_class)`.

## Inline modules and module bodies

- An inline module is written `Name := module:` or with braces and may nest; export it with `<public>` on the module itself and on each exported member (visibility levels in access.md).
- A module body holds definitions only: constants and variables with explicit types (`Value:int = 42`), functions, classes, interfaces, structs, enums, nested modules, type aliases, and refinement types. `Value := 42` is an error in a module body. A bare expression or call is an error.
- Modules are not values: they cannot be assigned, passed, or put in tuples.

## Paths

- Absolute paths start with `/`. Examples of absolute paths are `/Verse.org/Simulation`, `/Fortnite.com/Devices`, `/UnrealEngine.com/Temporary/Diagnostics`, and project paths such as `/YourGame/Player/Inventory` or `/user@fn.com/Module`. `Temporary` marks provisional Epic modules. Paths are case-sensitive.
- `/Verse.org/Verse` is in scope without a `using`, so `Print`, `ToString`, and the array methods compile in a file with no imports. Every path other than `/Verse.org/Verse` needs an import.
- Common standard names live in the following modules. `Print`, `Localize`, `Err`, `Concatenate`, the array methods, the math functions, `GetSecondsSinceEpoch`, `event`, and `message` live in `/Verse.org/Verse`. `Sleep`, `GetSession`, `agent`, `player`, and `session` live in `/Verse.org/Simulation`. `GetRandomInt`, `GetRandomFloat`, and `Shuffle` live in `/Verse.org/Random`. `color` and `NamedColors` live in `/Verse.org/Colors`. `awaitable` and `task` live in `/Verse.org/Concurrency`. `vector3` lives in `/Verse.org/SpatialMath`.

## `using` and `import`

- `using { /Verse.org/Random }` goes at file or module level only; it is an error inside a function, an expression, or a class body.
- Relative forms: `using { PlayerController }` (same folder), `using { Subsystems/WeaponSystem }`, `using { ../UI/MainMenu }`.
- Nested modules: import the enclosing module before the nested module (`using { GameSystems }` then `using { Inventory }`), or use the dotted path `using { GameSystems.Inventory }`, or qualify the name where it is used, `GameSystems.Inventory.Item`.
- `Utils := import(/MyProject/Utilities)` binds an alias accessed as `Utils.HelperFunction()`; combine the alias with `using { Utils }` to also bring members into scope. `import` accepts module paths only. Aliases are visible across all files of the module.
- A `using` is file-scoped: each file repeats its own `using` lines.
- Two modules cannot import each other; move the shared definitions or interfaces into a third module that both import.
- When two imports export the same name, qualify the call with the module path: `(/GameA/Combat:)CalculateDamage(10.0)`.
- A path qualifier such as `(/Verse.org/SpatialMath:)vector3` chooses among imported modules and does not import one; without the `using`, the name is an unknown identifier.

## Qualification and `(local:)`

- `(local:)Name` marks a local as distinct from a same-named module member, which matters when an imported module later gains a public name that collides with your local.
- `(local:)` is usable on parameters (`F((local:)X:int)`), locals, `for` iteration variables (`for ((local:)I := 0..10)`), `if` bindings, `block:` locals, and class `block:` locals (`set (my_class:)Value = (local:)Start`). A `(local:)` name cannot be redefined in a nested block.
- A plain local cannot take a class member's name (classes-interfaces.md). With `(local:)` such a local compiles and is separate from the member, although the Book says that currently no `(local:)` qualifier separates a local from a class member. The bare name is then rejected as ambiguous: the local is `(local:)Name`, and the member is `(class_name:)Name`.
- The general form is `(Qualifier:)Identifier`: `(class_name:)Member`, `(ModuleName:)Member`, `(Top.M:)F`, or an absolute path such as `(/GameA/Combat:)CalculateDamage`. `(Qualifier:)Identifier` can choose a module member over a same-named local.
- Strict no-shadowing applies to modules too: a nested module may take its enclosing module's name only when the nested module carries an explicit qualifier, `(Top.M:)M` (mutability.md).

## `using` on a local

- `using{E}` with a local or a parameter makes `E`'s members usable unqualified from that point to the end of the enclosing block, nested blocks included.
- Members present in two active `using` targets must be qualified (`Player.Health`).

## Module-scope variables and constants

- Module-scoped `var` must be a `weak_map`. The key type must carry `<module_scoped_var_weak_map_key>` (`player` and `session` do). Session-wide state uses `weak_map(session, t)` keyed by `GetSession():session`; player persistence uses `weak_map(player, t)` (persistable.md). An instance of a `<unique>` class may be a module-scope constant when the class is declared with `<allocates>` and its construction allocates no mutable memory. A class with no effect specifier constructs with `<transacts>`, the default, and the compiler rejects an instance of that class as a module-scope constant.

## Gotchas

- A module-scope constant that holds an instance of a `class<unique><allocates>` with a `var` field stops the build with the error "Runtime error while evaluating module", which names no file.
