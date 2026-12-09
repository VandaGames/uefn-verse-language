# Classes and interfaces: fields and archetype construction, initialization and `block:` clauses, inheritance and `super`, constructor functions, member shadowing and qualified member names, parametric classes and interfaces, class specifiers, interfaces

## Fields and archetype construction

- Classes are defined at module scope only.
- Fields: `Name:string` is immutable after construction; `var Health:int = 100` is mutable. Every field declares its type: `A := 5` and `var C := 5` at class scope are errors; struct and interface fields need types as well. A field without a default must be supplied at construction.
- Every method in a non-`<abstract>` class needs a body.
- Construction uses an archetype: `character{Name := "Aldric", Level := 5}`. Fields may be listed in any order, and fields with defaults may be omitted.
- `Self` is the current instance: pass it to helpers, return it for chaining, capture it in child objects (`child{Parent := Self}`).

## Initialization and `block:` clauses

- Field defaults may call only converging functions: `Abs`, natives whose digest signature carries `<converges>`, and archetype constructions. A call to any other native or to any user-defined function is a divergent-call error, `<computes>` functions included. When a field's value needs a call to a function that is not converging, either make the field `var` with a placeholder default and assign the field in a `block:` clause, or keep the field immutable and supply the value from a `<constructor>` function.
- `block:` clauses in the class body run at construction once every field is initialized (order under Constructor functions). They may set `var` fields and see the final value of every field, archetype-supplied and later-declared ones included. They cannot fail, cannot call `<suspends>` or `no_rollback` functions (effects.md), and may use `defer`. They are not allowed in interfaces, structs, or modules. Do not depend on the order in which the `block:` clauses of a subclass and of its parent class run, since that order differs between VMs: the Verse VM runs the subclass's clauses first, and the Blueprint VM runs the parent class's clauses first.
- A field default can read another field of its class or interface only when that field is `<final>` and declared earlier: after `Base<final>:int = 10`, the default `Double:int = Base * 2` compiles. The compiler rejects every other read of a field in a field default: a field that is not `<final>`, a field declared later, a field inherited from a supertype, an `@editable` field, the field being initialized, and any read written with `Self`. It reports the read with `Self` as not yet implemented and the read of an inherited field as not yet supported. In a struct, a field default cannot read another field at all. Epic's release notes say that a field default cannot read a `<localizes>` field or a field with accessor functions either. A field default may read a module-scope constant. Compute any other value that depends on another field in a class `block:` clause or in a constructor.
- An archetype may carry a `let:` clause: the clause holds declarations only, and the declarations are visible to the field initializers that follow the clause. In a constructor function, the archetype may also carry a `block:` clause, which runs when the constructor function is called and has no `Self`.

## Inheritance and `super`

- A subclass is declared as `child := class(parent):`. A class can inherit from at most one class and from any number of interfaces: `class<abstract>(base1, iface1, iface2)`. Inheriting from two classes is an error.
- Subclasses cannot redeclare a parent field as a new field. With `<override>` they can replace its default and, for an immutable field, narrow its type: `Item<override>:derived = derived{}` over `Item:base`. A `var` field keeps its exact type; narrowing it is an error.
- Method overrides need `<override>` and a signature that is a subtype of the overridden method's signature: parameter types may widen, the return type may narrow, and effects may be dropped but never added.
- `(super:)Method(Args)` calls the parent implementation of the current method (works with any effects, with overloads, and with qualified names). `super{Field := ...}` builds a parent-class instance. Virtual dispatch still applies inside the parent's code: `Self` stays the derived instance.
- On a class, `<final>` forbids subclassing. On a method, `<final>` forbids further overriding. On a field, `<final>` forbids setting the field in an archetype and requires a default. Interfaces and structs cannot be `<final>` themselves. An interface member can be `<final>` when it is a method with a body or a field with a default.
- `<final_super>` marks a class as the anchor of a type family: every descendant of the class belongs to that family. `component` is the `<final_super_base>` root. A component family starts with a class that derives directly from `component` and carries `<final_super>`; descendants of that class need no `<final_super>` of their own. A component of any class in a component family can be added to an entity, and an entity holds at most one component per family. `<final_super_base>` and the family-query functions `GetCastableFinalSuperClass` and `GetCastableFinalSuperClassFromType` are Epic-internal and do not compile.

## Constructor functions

- A constructor function is defined as `MakePlayer<constructor>(InName:string, InLevel:int) := player:` followed by field initializers such as `Name := InName`. The `<constructor>` specifier appears in the definition and on delegation calls (below); every other call omits the specifier: `MakePlayer("A", 5)`.
- Constructor functions can be overloaded by parameter signature.
- A constructor function cannot carry `<suspends>` but may carry effects such as `<computes>`, `<allocates>`, `<transacts>`, and `<decides>`. With `<decides>`, a constructor function can validate its arguments: `Level := block { InLevel > 0; InLevel <= MaxLevel; InLevel }`.
- A constructor body has no `Self`; initialization that needs the instance goes in a class `block:` clause.
- Delegation: initialize the subclass fields first, then call the parent constructor inside the archetype as `MakeEntity<constructor>(Name, Level * 100)`. A field initializer written after a constructor call is an error. Another constructor of the same class is called the same way. A field written before either kind of call keeps its value, and the called constructor initializes only the fields not yet written, although the Book says that a call of a same-class constructor replaces the fields written before it.
- Order: every field initializes before any class body `block:` runs. Defaults evaluate in declaration order. Archetype and constructor values are applied in place of the defaults, and a default replaced that way is never evaluated. The `block:` clauses then run in declaration order. With delegation the subclass fields are initialized first, then the parent constructor runs.

## Member shadowing and qualified member names

- A name that exists in an enclosing scope cannot be redefined in a nested one, regardless of definition order: a class method collides with a module-level function of the same name and parameter types, a class field collides with a module-level function of the same name, and a module collides with a function of the same name. A function imported with `using` collides with a class method of the same name and parameter types, and with a class field of the same name. A class method compiles beside a module-level or imported function of the same name when their parameter types are distinct (functions.md). A method local cannot take a class member's name either, unless it is written with `(local:)` (modules.md).
- In a class `c`, the qualified definition `(c:)F(X:int):int` lets the method `F` coexist with a module-level `F`; call the method as `c{}.F(10)` or `c{}.(c:)F(10)`.
- In a subclass `e` of `c`, `(e:)F` without `<override>` defines a new method alongside the inherited `F`: with `E` an instance of `e`, `E.(c:)F(10)` calls the inherited `F`, and `E.(e:)F(10)` calls the new method. An unqualified `E.F(10)` is then an error, because it matches both methods. `(super:)F(X)` inside a qualified override calls the parent class's version of that qualified method.
- Two interfaces declaring the same member are implemented separately: `(i:)B<override>(X:int):int` and `(j:)B<override>(...)`, accessed as `Obj.(i:)B(1)`. An interface may redefine a parent interface's method as `(k:)C(...)`, forcing implementers to provide both `(i:)C` and `(k:)C`.

## Parametric classes and interfaces

- A parametric class is declared as `container(t:type) := class:` with a field `Value:t`. Two type parameters are written `pair(t:type, u:type)`. An instance of a parametric class is constructed as `container(int){Value := 1}`. A type parameter can appear in method signatures and in field types, also nested inside another type such as `?t`.
- The variance of a parametric class in a type parameter `t` follows how the class uses `t`. A class that uses `t` only in return positions is covariant: `producer(player)` assigns to `producer(entity)`. A class that uses `t` only in parameter positions is contravariant: `consumer(entity)` assigns to `consumer(player)`. A class that uses `t` in both return and parameter positions is invariant, and assignment either way is an error. A class that does not use `t` is bivariant.
- A parametric class may refer to itself only through a field, and only with its own type parameters passed through unchanged and in order: `Next:?list_node(t)`, `Items:[]nested_list(t)`. Two parametric classes cannot refer to each other; fold them into one class with an enum tag. Inheriting from a type parameter, `class(t)`, is an error.
- Parametric interfaces `equivalence(t:type, u:type) := interface:` are implemented with specific types as arguments (`class(equivalence(int, comparable))`) or with the class's own type parameters (`comparable_equivalence(t:subtype(comparable)) := class(equivalence(t, comparable))`). A non-parametric interface can specialize a parametric interface and can then be a cast target: `int_handler := interface(generic_handler(int))`.
- Constrained parameters: `bounded_container(t:subtype(entity))`, `dynamic_handler(t:castable_subtype(component))`. A function's `where` clause declares one `t` for the whole signature: `Func(A:bounded_container(t), B:t where t:subtype(entity))`. The constraint in the `where` clause must be at least as tight as the parametric class's own; `where t:type` is an error for this `Func`.
- Parametric classes cannot be `<castable>`, cannot be `<persistable>`, and cannot be cast targets (`container(string)[C]` is an error). A non-parametric subclass of an instantiation can be `<castable>` and can be a cast target: `int_container := class<castable>(container(int))`. A parametric class may carry construction effects (effects.md), which are written once on the definition and apply to every instantiation.

## Class specifiers

| Specifier | Effect |
|---|---|
| `<public>`, `<internal>`, `<protected>`, `<private>` | Member and type visibility; default is internal (access.md). |
| `<concrete>` | Every field has a default, so an empty archetype constructs an instance. A subclass inherits `<concrete>`: each field that it adds needs a default as well, and it cannot be `<abstract>`, although the Book says that a concrete class may have subclasses that are not concrete. |
| `<unique>` | Identity equality with `=`/`<>` (same instance, not equal field values), so instances work as map keys. Only `<unique>` makes class instances comparable. |
| `<abstract>` | Not instantiable; may declare bodiless methods. |
| `<castable>` | Required only for types used as values (types.md): a cast through a type parameter, `t[Value]`, needs `t:castable_subtype(base)`, and only `<castable>` types can be passed for `t`. A cast to a named class or interface, `Type[Value]`, needs nothing. Subclasses inherit it with no way to opt out; parametric classes cannot carry it or be cast targets (above). |
| `<final>` | No subclasses (see Inheritance and `super`). |
| `<persistable>` | Storable in persistent `weak_map`s. The class needs `<final>` and cannot have `var` fields, `<unique>`, a parent class, or an interface (persistable.md). |
| `<computes>`, `<transacts>`, `<reads>`, `<writes>`, `<allocates>` | Effects of construction, which field defaults and `block:` clauses may not exceed (effects.md). |

`<unique>` details:
- On an interface, every implementing class and every child interface becomes comparable; one unique interface among several makes the class comparable.
- A `<unique>` object in a field default is created fresh per containing instance, also inside `array{}`, `option{}`, and `map{}` defaults (`C1.MyToken <> C2.MyToken`).
- Unique types are subtypes of `comparable`, so defining both `F(A:comparable)` and `F(A:unique_iface)` is an error (types.md).

## Interfaces

- An interface is declared as `damageable := interface:` and may hold bodiless methods, methods with default bodies, and fields with or without defaults. Interface fields may be `var`.
- Implementers use `<override>` on every method they define from the interface and on fields they redefine. Default bodies and defaulted fields are inherited. A field without a default is inherited too, so unless an override gives the field a value, construction must supply one (`c{Name := "A"}`; `c{}` is an error). Field and method overrides follow the class rules above.
- Interfaces extend interfaces: `combatant := interface(damageable, healable)`. Diamond inheritance merges shared members so each exists once; listing the same interface twice directly (`class(i, i)`) is an error.
- Two interfaces with same-named fields each keep their own storage in the implementing class, read as `(magical:)Power` and `(physical:)Power`.

## Gotchas
